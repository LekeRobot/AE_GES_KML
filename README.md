# KML to Google Earth Studio — After Effects Import Script

An After Effects ExtendScript (`.jsx`) that reads a KML file and draws its route path inside a Google Earth Studio composition.

## What it does

- Opens a `.kml` file via a file dialog
- Parses `LineString` coordinates and converts them from geographic (lon/lat) to After Effects world space using a Mercator projection
- Creates a shape layer with the route path, positioned and oriented in 3D space to match the Google Earth Studio globe
- Also handles `Point` placemarks by adding a null object at the correct 3D position

## Limitations

- No elevation data — all points are placed at sea level
- Route area limited to ~30 km (After Effects coordinate space constraint)

## Usage

1. Open After Effects with a Google Earth Studio composition active
2. Go to **File > Scripts > Run Script File…**
3. Select `KML_GES_Import.jsx`
4. Choose your `.kml` file in the dialog

## Credits

Developed by Rob Jolly, [Imagiscope](https://www.youtube.com/Imagiscope)  
Free to use. Commercial use prohibited.
