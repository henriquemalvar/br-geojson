English | [Português](README.pt-BR.md)

# br-geojson

Pre-built GeoJSON files of Brazilian states and municipalities (*municípios*, Brazil's local administrative divisions), enriched with metadata from IBGE (Brazil's national geography and statistics institute) and ready to use via CDN.

## What makes it different

Unlike similar datasets, each feature already includes the name, UF (federative unit, meaning a Brazilian state or the Federal District), IBGE code, and `hc-key`, ready to use with no runtime joins needed.

## Files

| File | Description |
|---|---|
| `dist/estados.geojson` | Polygons for all 26 states + the Federal District (DF), with metadata |
| `dist/estados-detalhado.geojson` | Same states and fields, with more faithful outlines and islands such as Fernando de Noronha |
| `dist/municipios/{UF}.geojson` | Municipality polygons by state, using the uppercase state abbreviation, such as `SP.geojson` |
| `dist/municipios/all.geojson` | All municipalities in a single FeatureCollection |
| `dist/municipios-index.json` | Lookup `{ "cd_geocmu": index }` for O(1) joins |

### Feature properties

**States:**

| Property | Example |
|---|---|
| `nome` | `"São Paulo"` |
| `sigla` | `"SP"` |
| `cd_geocuf` | `"35"` |
| `hc-key` | `"br-sp"` |

**Municipalities:**

| Property | Example |
|---|---|
| `nome` | `"Campinas"` |
| `uf` | `"SP"` |
| `cd_geocmu` | `"3509502"` |
| `hc-key` | `"br-sp-3509502"` |

## CDN (jsDelivr)

```
https://cdn.jsdelivr.net/gh/henriquemalvar/br-geojson@1.1.0/dist/estados.geojson
https://cdn.jsdelivr.net/gh/henriquemalvar/br-geojson@1.1.0/dist/estados-detalhado.geojson
https://cdn.jsdelivr.net/gh/henriquemalvar/br-geojson@1.1.0/dist/municipios/{UF}.geojson
https://cdn.jsdelivr.net/gh/henriquemalvar/br-geojson@1.1.0/dist/municipios/all.geojson
https://cdn.jsdelivr.net/gh/henriquemalvar/br-geojson@1.1.0/dist/municipios-index.json
```

`estados-detalhado.geojson` is available from version 1.1.0 onward. The other files are identical to those in 1.0.0.

## Accuracy

The boundaries are simplified. They are meant for thematic maps and data visualization, not for measuring area, defining borders, or determining which side of a boundary a point falls on.

| | `estados.geojson` | `estados-detalhado.geojson` |
|---|---:|---:|
| Source | IBGE Territorial Meshes API, v4 | IBGE Territorial Meshes API, v4 |
| Quality requested from IBGE | `minima` | `intermediaria` |
| Date | published 2026-03-25 | fetched 2026-12-26 |
| Size | 102 KB, 32 KB gzipped | 288 KB, 92 KB gzipped |
| Median boundary deviation | 0.57 km | 0.13 km |
| Deviation for 95% of the boundary | up to 2.4 km | up to 0.8 km |
| Maximum deviation | 16.3 km, in Maranhão (MA) | 11.0 km, in Rio Grande do Sul (RS) |
| Divergent area | 1.1% | 0.35% |

The reference is the `maxima` quality from the same API, fetched on 2026-12-26. It is also an IBGE representation, so these numbers measure loss relative to that reference, not real-world ground error. The v4 API does not report the year of the mesh.

Deviation was measured along points spaced at most 250 m apart, in both directions, on the largest polygon of each UF, using an equal-area projection centered on that UF. The median deviation, 95% deviation, and divergent area rows report the median across all 27 UFs. Divergent area is the area belonging to only one of the two outlines, divided by the reference area.

### When to use each file

- **`estados.geojson`**: full-country maps of Brazil, thumbnails, and pages where file size matters.
- **`estados-detalhado.geojson`**: zoomed-in views of a state or region, print, and large screens.
- **Full IBGE mesh**: area calculations, border definitions, and locating points near boundaries.

The detailed file includes Fernando de Noronha, which is missing from `estados.geojson`. This extends the auto-fit bounding box for Brazil to the east and for Pernambuco to the east and north. Trindade and several small islands do not appear in either file.

Both files share the same fields, but the states appear in a different order. To swap one for the other, match your data by `cd_geocuf`, `sigla`, or `hc-key`, never by position.

The municipality files use `minima` quality. About half of them have more than 6.5% divergent area compared to the reference, and the difference grows larger for small municipalities.

## Regenerating the data

Requires Python 3.8+, with no external dependencies.

```bash
python3 build_ibge_geojson.py
# To force reprocessing:
python3 build_ibge_geojson.py --force
```

`--force` only rewrites the municipality files. To fetch the states again, delete the corresponding file in `dist/` first.

## Data sources

[IBGE: Malhas Territoriais (Territorial Meshes)](https://servicodados.ibge.gov.br/api/docs/malhas) and [IBGE: Localidades (Localities)](https://servicodados.ibge.gov.br/api/docs/localidades)

## Disclaimer

This project provides geographic boundaries only, built from public data. It does not include electoral data such as votes, polls, or results.

It is an independent project with no affiliation with IBGE, TSE (Brazil's Superior Electoral Court), political parties, or candidates. Use by third parties does not imply involvement, endorsement, or agreement by the author, who does not review or take responsibility for content created with this data.

For official election results, see [TSE](https://www.tse.jus.br).

## License

The project has two parts, under different licenses:

| Part | License | Credit |
|---|---|---|
| Data in `dist/` | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), full text in [LICENSE](LICENSE) | Required, to IBGE |
| The project's own code and documentation | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/), full text in [LICENSE-CODE](LICENSE-CODE) | Optional |

IBGE makes its Municipal Digital Mesh (*Malha Municipal Digital*) and everything derived from it available under a license compatible with CC BY 4.0, according to its [2025 methodological notes](https://biblioteca.ibge.gov.br/visualizacao/livros/liv102268.pdf) (in Portuguese), page 11 of the PDF. You may use, adapt, and sell the data, as long as you give credit and indicate the modifications. IBGE accepts no liability for how the data is used, as stated on pages 10 and 11 of the same document.

Version 1.0.0 was published with CC0 stated for everything. That was wrong for the data: credit to IBGE is also required if you use that version.

## Attribution

**Required.** When publishing or sharing the maps, copy this line:

> Data: [IBGE](https://www.ibge.gov.br), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Simplified boundaries, with fields adapted by [br-geojson](https://github.com/henriquemalvar/br-geojson).

What changed from the original IBGE mesh:

- the boundaries are the simplified versions served by IBGE's own API, in `minima` and `intermediaria` quality;
- the fields were replaced with name, UF, IBGE code, and `hc-key`;
- the municipalities were grouped into one file per UF and one nationwide file.

If you make further modifications, indicate them too.

**Optional.** If you would like to credit the project's author, it is much appreciated:

> Map: [br-geojson](https://github.com/henriquemalvar/br-geojson), by Henrique Malvar

## Related projects

- [tbrugz/geodata-br](https://github.com/tbrugz/geodata-br)
- [datasets/geo-countries](https://github.com/datasets/geo-countries)
- [johan/world.geo.json](https://github.com/johan/world.geo.json)
