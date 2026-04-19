# Three.js Voronoi Gallery

A collection of interactive 3D Voronoi diagram visualizations using Three.js.

## Files

- **index.html** - 3D Voronoi diagram with height representation
- **voronoi.html** - 3D Voronoi cells with random heights and colors
- **voronoi-flat.html** - Flat 2D Voronoi diagram (shader version)
- **voronoi-simple.html** - Flat 2D Voronoi diagram (simple version)
- **voronoi-geometry.html** - Flat 2D Voronoi diagram using VoronoiGeometry
- **server.py** - Simple HTTP server for running the examples

## Running the Examples

Due to CORS restrictions when running from the file system, you need to run a local web server.

### Using Python (Recommended)

1. Make sure you have Python installed
2. Run the server:
   ```bash
   python server.py
   ```
3. Open your browser to `http://localhost:8000`

### Using Node.js

1. Install http-server:
   ```bash
   npm install -g http-server
   ```
2. Run the server:
   ```bash
   http-server -p 8000
   ```
3. Open your browser to `http://localhost:8000`

## Features

All examples include:
- Interactive controls (click and drag to rotate, scroll to zoom)
- Auto-rotation that stops on user interaction
- Responsive design that adapts to window size
- Beautiful lighting and shadows

## Voronoi Diagrams

A Voronoi diagram partitions a plane into regions based on distance to a set of points (seeds). Each region consists of all points closer to one seed than any other. This creates a tessellation pattern that's useful in many fields including biology, geography, and computer graphics.