# Beat Bogey courses

10,135 golf courses for [Beat Bogey](https://github.com/pango07/beat-bogey), the free golf GPS: 8,884 in the US, 883 in Canada and 368 in New Zealand. Archives by state or province, and `NZ` for New Zealand.

You don't need to download anything by hand. In the app's folder, run:

```
npm run courses -- CA
```

- `CA.tar.gz` and the rest: one JSON file a course, with its yardages, greens, 3D ground and trees. The [format](https://github.com/pango07/beat-bogey/blob/main/docs/COURSE_FORMAT.md) is written down. `CA-2.tar.gz` holds what was added or changed after `CA.tar.gz`, and so on.
- Some courses go without something, like a green's outline or a par the map doesn't have. The last part of their line in `catalog.json` says what.
- `catalog.json`: every course in here. The ones under `open` have their greens but no hole numbers, because the map doesn't have them. The player numbers those, and the numbers aren't in here.
- `waiting.json`: courses that aren't ready, and what the map is missing.

Course missing or wrong? [Fix it on OpenStreetMap](https://github.com/pango07/beat-bogey/blob/main/CONTRIBUTING.md#fix-or-add-a-course) and it goes in the next build. Always check the card on the first tee.

## License

[Open Database License](LICENSE). Use it for anything, keep the credit, and share your changes the same way. © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright). Heights: U.S. Geological Survey, Natural Resources Canada, Land Information New Zealand and Copernicus. Trees: Meta and World Resources Institute, CC BY 4.0. [Full credits](DATA-LICENSE.md).
