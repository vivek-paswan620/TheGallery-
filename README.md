# TheGallery-
The Gallery made of collaboration with cursor ai


# TheGallery — Photo Gallery

A premium dark-themed photo library and viewing gallery built with Vite, React, TypeScript, Tailwind CSS, and Framer Motion.

## Features

- **Responsive masonry grid** with staggered fade-in animations
- **Full-screen lightbox** with prev/next navigation and keyboard shortcuts (← → Esc)
- **Album filtering** via sidebar (Nature, Urban, Portrait, Abstract, Travel, Uploads)
- **Search** by title, tags, or album name
- **Lazy loading** with blur placeholders
- **Drag-and-drop uploads** stored in IndexedDB (persists across sessions)

## Getting Started

```bash
cd photo-gallery
npm install
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) in your browser.

## Scripts

| Command         | Description              |
| --------------- | ------------------------ |
| `npm run dev`   | Start development server |
| `npm run build` | Production build         |
| `npm run preview` | Preview production build |

## Project Structure

```
src/
├── components/   GalleryGrid, PhotoCard, Lightbox, AlbumSidebar, UploadZone, SearchBar, Header
├── hooks/        usePhotos, useLightbox
├── data/         Sample photos & IndexedDB storage
├── types/        TypeScript interfaces
└── App.tsx       Main application layout
```

## Tech Stack

- [Vite](https://vitejs.dev/) — Build tool
- [React 18](https://react.dev/) — UI framework
- [TypeScript](https://www.typescriptlang.org/) — Type safety
- [Tailwind CSS](https://tailwindcss.com/) — Styling
- [Framer Motion](https://www.framer.com/motion/) — Animations

## Sample Data

25 curated photos from Unsplash and Picsum are included. Uploaded photos are saved to your browser's IndexedDB and appear in the **Uploads** album.
