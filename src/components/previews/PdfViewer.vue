<template>
  <div ref="container" class="pdf-viewer">
    <div ref="pdf-wrapper" class="pdf-wrapper" oncontextmenu="return false">
      <div
        v-show="!isLoading && !hasError"
        class="pdf-subwrapper"
        ref="pdf-subwrapper"
      >
        <canvas ref="pdf-canvas" class="pdf-canvas"></canvas>
      </div>
      <spinner v-if="isLoading" />
    </div>
    <div class="overlay" v-if="hasError">
      {{ $t('preview.broken') }}
    </div>
  </div>
</template>

<script>
import { markRaw } from 'vue'
import * as pdfjsLib from 'pdfjs-dist'
import panzoom from 'panzoom'

import { domMixin } from '@/components/mixins/dom'

import Spinner from '@/components/widgets/Spinner.vue'

// Use unpkg CDN for PDF.js worker
pdfjsLib.GlobalWorkerOptions.workerSrc = `https://unpkg.com/pdfjs-dist@${pdfjsLib.version}/build/pdf.worker.min.mjs`

export default {
  name: 'pdf-viewer',

  mixins: [domMixin],

  components: {
    Spinner
  },

  props: {
    defaultHeight: {
      type: Number,
      default: 0
    },
    fullScreen: {
      type: Boolean,
      default: false
    },
    preview: {
      type: Object,
      default: () => {}
    },
    panzoom: {
      type: Boolean,
      default: false
    }
  },

  emits: [
    'loaded',
    'size-changed',
    'page-changing',
    'page-changed',
    'pdf-loaded',
    'pdf-error'
  ],

  data() {
    return {
      isLoading: true,
      hasError: false,
      pdfDoc: null,
      currentPage: 1,
      totalPages: 0,
      pageWidth: 0,
      pageHeight: 0,
      lastPreviewId: null,
      panzoomInstance: null,
      // Zoom-related state
      currentZoom: 1,
      baseScale: 1, // Scale to fit container
      renderScale: 1, // Actual render scale (baseScale * zoom factor for quality)
      renderDebounceTimer: null,
      renderTask: null
    }
  },

  mounted() {
    this.container = this.$refs.container
    this.pdfWrapper = this.$refs['pdf-wrapper']
    this.pdfSubWrapper = this.$refs['pdf-subwrapper']
    this.pdfCanvas = this.$refs['pdf-canvas']

    if (this.defaultHeight > 0) {
      this.container.style.height = this.defaultHeight + 'px'
    }

    if (this.preview?.id) {
      this.loadPdf()
    }

    window.addEventListener('resize', this.onWindowResize)
  },

  beforeUnmount() {
    window.removeEventListener('resize', this.onWindowResize)
    if (this.renderDebounceTimer) {
      clearTimeout(this.renderDebounceTimer)
    }
    if (this.panzoomInstance) {
      this.panzoomInstance.dispose()
    }
    if (this.pdfDoc) {
      this.pdfDoc.destroy()
    }
  },

  computed: {
    pdfUrl() {
      if (this.preview?.id) {
        return `/api/pictures/originals/preview-files/${this.preview.id}.pdf`
      }
      return ''
    }
  },

  methods: {
    async loadPdf() {
      if (!this.pdfUrl) return

      this.isLoading = true
      this.hasError = false

      try {
        // Load PDF with credentials for API authentication
        const loadingTask = pdfjsLib.getDocument({
          url: this.pdfUrl,
          withCredentials: true
        })
        // Use markRaw to prevent Vue from making pdfDoc reactive
        // Vue's Proxy breaks PDF.js private class fields
        this.pdfDoc = markRaw(await loadingTask.promise)
        this.totalPages = this.pdfDoc.numPages
        this.currentPage = 1

        // Set loading to false first so canvas becomes visible (it's hidden by v-show)
        this.isLoading = false

        // Wait for DOM to update with canvas visible
        await this.$nextTick()
        await this.renderPage(this.currentPage)

        this.$emit('pdf-loaded', { totalPages: this.totalPages })
        this.$emit('loaded')
        this.setupPanZoom()
      } catch (error) {
        console.error('[PdfViewer] Error loading PDF:', error)
        this.isLoading = false
        this.hasError = true
        this.$emit('pdf-error', error)
      }
    },

    async renderPage(pageNumber, zoomScale = null) {
      if (!this.pdfDoc || pageNumber < 1 || pageNumber > this.totalPages) return

      try {
        const page = await this.pdfDoc.getPage(pageNumber)

        // Get canvas directly from ref to ensure we have the current element
        const canvas = this.$refs['pdf-canvas']
        if (!canvas) return
        this.pdfCanvas = canvas

        // Get the original page dimensions
        const originalViewport = page.getViewport({ scale: 1 })

        // Calculate container dimensions
        const containerWidth = this.$refs.container?.offsetWidth || 800
        const containerHeight =
          this.defaultHeight || this.$refs.container?.offsetHeight || 400

        // Calculate base scale to fit container
        const scaleX = containerWidth / originalViewport.width
        const scaleY = containerHeight / originalViewport.height
        this.baseScale = Math.min(scaleX, scaleY, 2) * 0.9 // 90% to leave some margin

        // Calculate render scale for high-quality zoom
        // Use device pixel ratio as minimum, and increase when zoomed
        const dpr = window.devicePixelRatio || 1
        const zoom = zoomScale || this.currentZoom || 1
        // Render at higher resolution: base * max(dpr, zoom) for crisp display
        this.renderScale = this.baseScale * Math.max(dpr, Math.min(zoom, 4))

        // Display dimensions (what user sees)
        const displayWidth = originalViewport.width * this.baseScale
        const displayHeight = originalViewport.height * this.baseScale

        // Render dimensions (actual canvas pixels for quality)
        const renderViewport = page.getViewport({ scale: this.renderScale })

        const context = canvas.getContext('2d')
        if (!context) return

        // Set canvas to render size (high resolution)
        canvas.width = renderViewport.width
        canvas.height = renderViewport.height
        // Display at base size (CSS scales down the high-res canvas)
        canvas.style.width = displayWidth + 'px'
        canvas.style.height = displayHeight + 'px'

        // Fill with white background first (PDFs typically have white background)
        context.fillStyle = '#ffffff'
        context.fillRect(0, 0, canvas.width, canvas.height)

        this.pageWidth = displayWidth
        this.pageHeight = displayHeight

        const renderContext = {
          canvasContext: context,
          viewport: renderViewport
        }

        if (this.renderTask) {
          try {
            this.renderTask.cancel()
          } catch (error) {
            // Ignore render cancellation errors
          }
        }
        this.renderTask = markRaw(page.render(renderContext))
        await this.renderTask.promise

        this.$nextTick(() => {
          this.emitSizeChanged()
        })
      } catch (error) {
        if (error?.name !== 'RenderingCancelledException') {
          console.error('[PdfViewer] Error rendering PDF page:', error)
        }
      }
    },

    calculateViewport(page) {
      const originalViewport = page.getViewport({ scale: 1 })

      // Calculate the scale to fit within the container
      const containerWidth = this.container?.offsetWidth || 800
      const containerHeight =
        this.defaultHeight || this.container?.offsetHeight || 600

      const scaleX = containerWidth / originalViewport.width
      const scaleY = containerHeight / originalViewport.height
      const scale = Math.min(scaleX, scaleY, 2) // Cap at 2x for performance

      return page.getViewport({ scale })
    },

    emitSizeChanged() {
      if (!this.pdfCanvas || !this.container) return

      const canvasRect = this.pdfCanvas.getBoundingClientRect()
      const containerRect = this.container.getBoundingClientRect()

      const top = canvasRect.top - containerRect.top
      const left = canvasRect.left - containerRect.left
      const width = canvasRect.width
      const height = canvasRect.height

      this.$emit('size-changed', { width, height, top, left, source: 'pdf' })
    },

    onWindowResize() {
      if (this.pdfDoc && this.currentPage) {
        this.renderPage(this.currentPage)
      }
    },

    // Navigation methods
    async goToPage(pageNumber) {
      if (pageNumber < 1 || pageNumber > this.totalPages) return null
      if (pageNumber === this.currentPage) return this.currentPage

      // Emit before page changes so annotation canvas can be cleared
      this.$emit('page-changing', pageNumber)

      this.currentPage = pageNumber
      // Reset panzoom transform without re-rendering (renderPage below handles it)
      if (this.panzoomInstance) {
        this.panzoomInstance.moveTo(0, 0)
        this.panzoomInstance.zoomAbs(0, 0, 1)
        this.currentZoom = 1
      }
      await this.renderPage(pageNumber)
      this.$emit('page-changed', pageNumber)
      return pageNumber
    },

    async nextPage() {
      if (this.currentPage < this.totalPages) {
        return this.goToPage(this.currentPage + 1)
      }
      return null
    },

    async previousPage() {
      if (this.currentPage > 1) {
        return this.goToPage(this.currentPage - 1)
      }
      return null
    },

    getCurrentPage() {
      return this.currentPage
    },

    getTotalPages() {
      return this.totalPages
    },

    // Dimension methods
    getNaturalDimensions() {
      return {
        width: this.pageWidth,
        height: this.pageHeight
      }
    },

    getDimensions() {
      if (!this.pdfCanvas) {
        return { width: 0, height: 0 }
      }
      return {
        width: this.pdfCanvas.width,
        height: this.pdfCanvas.height
      }
    },

    setupPanZoom() {
      if (!this.panzoom) return

      const canvas = this.$refs['pdf-canvas']
      if (!canvas) return

      // Dispose existing instance if any
      if (this.panzoomInstance) {
        this.panzoomInstance.dispose()
      }

      // Create new panzoom instance on the canvas directly
      this.panzoomInstance = panzoom(canvas, {
        maxZoom: 5,
        minZoom: 1,
        // Zoom speed
        zoomSpeed: 0.065,
        // Filter to only allow left mouse button for panning
        beforeMouseDown: e => {
          // Allow panning with left mouse button only
          return e.button === 0
        },
        // beforeWheel returns true to IGNORE event, false to ALLOW
        beforeWheel: e => {
          // Prevent page scroll
          e.preventDefault()
          return false // false = allow zoom (don't ignore)
        },
        // Pinch zoom on trackpad
        pinchSpeed: 1
      })

      // Listen for zoom changes to re-render at higher quality
      this.panzoomInstance.on('zoom', e => {
        const transform = this.panzoomInstance.getTransform()
        this.currentZoom = transform.scale
        this.scheduleHighQualityRender()
      })

      // Start paused - panzoom is activated via zoom/pan button in toolbar
      this.pausePanZoom()
    },

    scheduleHighQualityRender() {
      // Debounce re-renders - only render after user stops zooming
      if (this.renderDebounceTimer) {
        clearTimeout(this.renderDebounceTimer)
      }

      // Check if we need a higher quality render
      const dpr = window.devicePixelRatio || 1
      const currentRenderZoom = this.renderScale / this.baseScale
      const neededRenderZoom = Math.max(dpr, Math.min(this.currentZoom, 4))

      // Only re-render if zoom exceeds current render quality by significant amount
      if (neededRenderZoom > currentRenderZoom * 1.2) {
        this.renderDebounceTimer = setTimeout(() => {
          this.renderPage(this.currentPage, this.currentZoom)
        }, 300) // Wait 300ms after last zoom action
      }
    },

    resetPanZoom() {
      if (this.panzoomInstance) {
        // Reset to original position and scale
        this.panzoomInstance.moveTo(0, 0)
        this.panzoomInstance.zoomAbs(0, 0, 1)
        this.currentZoom = 1
        // Re-render at base quality
        this.renderPage(this.currentPage, 1)
      }
    },

    pausePanZoom() {
      if (this.panzoomInstance) {
        this.panzoomInstance.pause()
      }
    },

    resumePanZoom() {
      if (this.panzoomInstance) {
        this.panzoomInstance.resume()
      }
    }
  },

  watch: {
    'preview.id'(newId) {
      if (newId && newId !== this.lastPreviewId) {
        this.lastPreviewId = newId
        if (this.pdfDoc) {
          this.pdfDoc.destroy()
          this.pdfDoc = null
        }
        this.loadPdf()
      }
    },

    fullScreen(newVal, oldVal) {
      // Reset panzoom when entering/exiting fullscreen
      this.resetPanZoom()

      // Hide canvas during transition to prevent flash
      const canvas = this.$refs['pdf-canvas']
      if (canvas) {
        canvas.style.visibility = 'hidden'
      }

      // Wait for fullscreen transition to complete before re-rendering
      // Use longer timeout to ensure container dimensions have fully updated
      setTimeout(() => {
        if (this.pdfDoc && this.currentPage) {
          this.renderPage(this.currentPage).then(() => {
            // Show canvas after render
            if (canvas) {
              canvas.style.visibility = 'visible'
            }
            // Re-setup panzoom after render with new dimensions
            this.setupPanZoom()
            // Emit size-changed to update annotation canvas position
            this.$nextTick(() => {
              this.emitSizeChanged()
            })
          })
        }
      }, 200)
    },

    defaultHeight() {
      this.$nextTick(() => {
        if (this.container) {
          this.container.style.height = this.defaultHeight + 'px'
        }
        if (this.pdfDoc && this.currentPage) {
          this.renderPage(this.currentPage)
        }
      })
    }
  }
}
</script>

<style lang="scss" scoped>
.pdf-viewer {
  display: flex;
  flex-direction: column;
  align-content: flex-end;
  border-radius: 5px;
  height: 100%;
  width: 100%;
}

.pdf-wrapper {
  flex: 1;
  border-radius: 5px;
  display: flex;
  background: $dark-grey-light;
  align-items: center;
  justify-content: center;
  text-align: center;
  width: 100%;
  z-index: 300;
  margin: auto;
  overflow: hidden;
}

.pdf-subwrapper {
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
}

.pdf-canvas {
  display: block;
  transform-origin: center center;
}

.overlay {
  position: absolute;
  inset: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  background: rgba(0, 0, 0, 0.5);
  color: $white;
}

.spinner {
  margin-top: 1em;
  margin-bottom: 1em;
}
</style>
