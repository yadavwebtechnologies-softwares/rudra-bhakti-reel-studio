# Rudra Bhakti Reel Studio

An AI-assisted video creation application designed to transform story ideas into planned visual scenes and export them as MP4 videos.

## Features

- AI-assisted story planning
- Automatic storyboard creation
- Scene-by-scene image generation
- Visual reference image support
- Character and visual continuity management
- Master background generation
- Reference image storage using IndexedDB
- Scene image composition
- Automatic camera movement
- Cinematic scene transitions
- MP4 video export
- Export progress tracking

## Technology Stack

- React
- JavaScript
- Vite
- Cloudflare Workers
- Cloudflare Workers AI integration
- FFmpeg.wasm
- IndexedDB
- HTML5
- CSS3

## Architecture

**Frontend:** React and Vite.

**Backend/API:** Cloudflare Workers.

**AI Integration:** Backend-connected AI services for story planning and scene image generation.

**Local Storage:** IndexedDB for persistent reference image storage.

**Video Processing:** FFmpeg.wasm for browser-based MP4 rendering.

## Project Structure

- `src/App.jsx` – Main application interface and workflow
- `src/api.js` – Backend API integration
- `src/videoExport.js` – Video rendering and export
- `src/style.css` – Application styling
- `src/main.jsx` – Application entry point
- `package.json` – Project dependencies and scripts

## Project Purpose

Developed as an independent AI-assisted creative application combining storyboard planning, reference-based image generation and browser-based video processing.

## Developer

Yadav Subba

GitHub: https://github.com/yadavwebtechnologies-softwares
