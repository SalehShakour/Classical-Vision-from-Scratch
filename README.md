# Classical Vision from Scratch

Implementations of classical computer graphics and image processing algorithms, built manually using NumPy and OpenCV without relying on high-level library functions.

Course work for **Computer Graphics**, First Semester 2024-2025 (1403-1404), Amirkabir University of Technology.

---

## Projects

### [MRI Segmentation and Interpolation](./image-denoising-and-fft-compression.ipynb)

Implements region growing segmentation on a color brain MRI image to separate gray and white matter. The algorithm expands from hand-picked seed points by comparing neighbor intensity against a threshold. Two modes are implemented: constant (reference stays fixed at the seed average) and average (reference updates each iteration).

The second part loads a DICOM medical image, extracts metadata (modality, bit depth, body part), spatially downsamples the pixel array, then restores it using three interpolation methods. Nearest-neighbor, bilinear, and bicubic results are compared side by side.

### [Image Filtering and Edge Detection](./image-filtering-and-edge-detection.ipynb)

Starts with a general convolution function that handles both grayscale and color images, demonstrated with Laplacian and sharpening kernels. A parameterized Laplacian kernel is also implemented where an alpha value controls the contribution of diagonal versus axis-aligned neighbors.

Edge detection is implemented from scratch for three methods. Sobel and Prewitt use first-order derivative kernels and produce directional gradient maps. Canny is implemented as the full five-stage pipeline: Gaussian blurring, Sobel gradient computation, non-maximum suppression, double thresholding, and edge tracking by hysteresis. All three are compared on both clean and noisy images.

### [Perspective Transform and Homography](./mri-segmentation-interpolation.ipynb)

Covers the theory and implementation of homographic transformation. The homography matrix is estimated manually from four point correspondences using the Direct Linear Transform (DLT), solving the resulting 8x8 linear system with `np.linalg.solve`.

The transformation is applied via inverse warping: each output pixel is mapped back to the source image through the inverse homography, with bilinear interpolation for sub-pixel accuracy. This is applied to a general image transformation task and then to document rectification, where a skewed document photo is mapped to a flat rectangle.

### [Image Denoising and FFT Compression](./perspective-transform-and-homography.ipynb)

Covers three families of spatial filters and one frequency-domain method.

For salt-and-pepper noise, a standard median filter is compared against a decision-based median filter that only touches pixels at value 0 or 255. An improved variant is also implemented that pre-filters with a standard median pass and uses an adaptive expanding window when no healthy neighbors are found, handling heavy noise densities where the basic version fails.

For Gaussian noise, a hand-built Gaussian kernel is applied at three sizes (3x3, 5x5, 7x7) to show the trade-off between noise suppression and edge blurring. A bilateral filter is then implemented, adding an intensity-similarity weight so that smoothing is applied across flat regions but not across edges.

The final section transforms an image to the frequency domain using 2D FFT, visualizes the magnitude spectrum, and implements compression by zeroing the lowest-magnitude frequency coefficients and reconstructing from the remaining 10%.

---

## Dependencies

```
opencv-python
numpy
matplotlib
Pillow
requests
pydicom
```

