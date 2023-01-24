# Layer ID naming

Selectable layers should follow the pattern `{prefix}_{suffix}` where:
- **prefix** can be one of
  - ponding-raster
  - piezo-elev-raster
- **suffix** can be a number in [1; 12]


| id                            | type       | Selected by default | selector | Group name           |
| ----------------------------- | ---------- | ------------------- | -------- | -------------------- |
| piezometer_locations          | circle     | y                   | y        | Piezometer location  |
| data_extent                   | line       | y                   | y        | Projet extent        |
| approximate_development_limit | line       | y                   | y        | Projet extent        |
| topo_clipped                  | line       | n                   | y        | Topography           |
| hillshade                     | raster     | n                   | y        | Hillshade            |
| background                    | background | y                   | n        | bachground           |
| natural_earth                 | raster     | y                   | n        | bachground           |
| ponding-raster_2              | raster     | n                   | y        | Ponding              |
| ponding-raster_3              | raster     | n                   | y        | Ponding              |
| ponding-raster_4              | raster     | n                   | y        | Ponding              |
| ponding-raster_5              | raster     | n                   | y        | Ponding              |
| ponding-raster_6              | raster     | n                   | y        | Ponding              |
| ponding-raster_7              | raster     | n                   | y        | Ponding              |
| ponding-raster_8              | raster     | n                   | y        | Ponding              |
| ponding-raster_9              | raster     | n                   | y        | Ponding              |
| ponding-raster_10             | raster     | n                   | y        | Ponding              |
| ponding-raster_11             | raster     | n                   | y        | Ponding              |
| ponding-raster_12             | raster     | n                   | y        | Ponding              |
| ponding-raster_1              | raster     | n                   | y        | Ponding              |
| piezo-elev-raster_2           | raster     | n                   | y        | Piezometer elevation |
| piezo-elev-raster_3           | raster     | n                   | y        | Piezometer elevation |
| piezo-elev-raster_4           | raster     | n                   | y        | Piezometer elevation |
| piezo-elev-raster_5           | raster     | n                   | y        | Piezometer elevation |
| piezo-elev-raster_6           | raster     | n                   | y        | Piezometer elevation |
| piezo-elev-raster_7           | raster     | n                   | y        | Piezometer elevation |
| piezo-elev-raster_8           | raster     | n                   | y        | Piezometer elevation |
| piezo-elev-raster_9           | raster     | n                   | y        | Piezometer elevation |
| piezo-elev-raster_10          | raster     | n                   | y        | Piezometer elevation |
| piezo-elev-raster_11          | raster     | n                   | y        | Piezometer elevation |
| piezo-elev-raster_12          | raster     | n                   | y        | Piezometer elevation |
| piezo-elev-raster_1           | raster     | n                   | y        | Piezometer elevation |
| piezo_contour_1               | line       | n                   | y        | Piezometer contours  |
| piezo_contour_10              | line       | n                   | y        | Piezometer contours  |
| piezo_contour_11              | line       | n                   | y        | Piezometer contours  |
| piezo_contour_12              | line       | n                   | y        | Piezometer contours  |
| piezo_contour_2               | line       | n                   | y        | Piezometer contours  |
| piezo_contour_3               | line       | n                   | y        | Piezometer contours  |
| piezo_contour_4               | line       | n                   | y        | Piezometer contours  |
| piezo_contour_5               | line       | n                   | y        | Piezometer contours  |
| piezo_contour_6               | line       | n                   | y        | Piezometer contours  |
| piezo_contour_7               | line       | n                   | y        | Piezometer contours  |
| piezo_contour_8               | line       | n                   | y        | Piezometer contours  |
| piezo_contour_9               | line       | n                   | y        | Piezometer contours  |
| text-piezo_contour_1          | symbol     | n                   | y        | Piezometer contours  |
| text-piezo_contour_10         | symbol     | n                   | y        | Piezometer contours  |
| text-piezo_contour_11         | symbol     | n                   | y        | Piezometer contours  |
| text-piezo_contour_12         | symbol     | n                   | y        | Piezometer contours  |
| text-piezo_contour_2          | symbol     | n                   | y        | Piezometer contours  |
| text-piezo_contour_3          | symbol     | n                   | y        | Piezometer contours  |
| text-piezo_contour_4          | symbol     | n                   | y        | Piezometer contours  |
| text-piezo_contour_5          | symbol     | n                   | y        | Piezometer contours  |
| text-piezo_contour_6          | symbol     | n                   | y        | Piezometer contours  |
| text-piezo_contour_7          | symbol     | n                   | y        | Piezometer contours  |
| text-piezo_contour_8          | symbol     | n                   | y        | Piezometer contours  |
| text-piezo_contour_9          | symbol     | n                   | y        | Piezometer contours  |