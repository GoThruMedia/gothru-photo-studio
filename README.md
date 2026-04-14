# Gothru Photo Studio

GoThru Photo Studio is a comprehensive desktop application developed by GoThru Media Inc., designed for managing, editing, and processing both standard and 360-degree panoramic photos. Built with a modern technology stack, it provides robust batch processing and specialized 360 image manipulation tools locally on your machine.

## 🌟 Key Features

*   **Image Editing Suite:**
    *   **Image Straightener:** Correct the horizon and orient 360 panoramic images precisely with an interactive viewer.
    *   **AI Nadir Patching:** Utilize AI to accurately patch and conceal the nadir (bottom/tripod footprint) of 360 photos.
    *   **Logo Nadir Patching:** Apply custom logos to the nadir of 360 images.
    *   **Image Resize:** Batch resize images efficiently.
    *   **Minify JPG:** Compress and optimize JPEG images to save space without losing visual quality.
*   **File Management:** Built-in tools for organizing and handling your photography assets.
*   **Map Integration:** Geo-tagging and location viewing support utilizing MapLibre.
*   **Uploading:** Streamlined tools to upload processed tours or media.

## 🛠 Technology Stack

This application utilizes a powerful, modern stack:

*   **Frameworks:** [Electron](https://www.electronjs.org/), [React 18](https://react.dev/), [Vite](https://vitejs.dev/)
*   **Language:** TypeScript
*   **Styling & UI:** [Tailwind CSS](https://tailwindcss.com/), [HeroUI](https://heroui.com/)
*   **State Management:** Redux
*   **Image Processing & Viewers:** `sharp`, ExifTool (`exiftool-vendored`), React Three Fiber & Drei (for 360 viewing), `zoomist`
*   **Architecture:** Feature-based modular architecture to ensure scalability and maintainability.

##  License

This project is licensed under the MIT License.
