# Lukvytsia Scenery

Lukvytsia (Луквиця), a small grass airfield in the foothills of the Carpathians, Ivano-Frankivsk Region, Ukraine, for **X-Plane 12** and **Microsoft Flight Simulator 2024**: the clubhouse, the wooden chapel, the farmhouse and the Mi-2 helicopter trainer.

| | |
|---|---|
| Code | ZBK6 (local code); `XUK002A` in X-Plane 12, `UKPA` in MSFS 2024 |
| Position | 48.756 N, 24.276 E, 1793 ft |
| Runway | 09/27 grass, 557 x 40 m |
| Stands | two on the grass: by the chapel and east of the clubhouse |
| Frequency | AFIS 123.450 |

The runway size, the elevation and the frequency are those of the X-Plane Scenery Gateway airport. Do not use this scenery for real-world navigation.

## About the airfield

The airfield was set up by the aviator Stepan Krasilych in his home village, as a base for teaching flying.

- **The camp.** The Plast flying camp "Chota Krylatykh" was organised here in 1993, and its first training camp was held in 1996. Its courses include paragliding, hang gliding, model aircraft and air law.
- **The lake** beside the field was made for the camp by damming a small valley.
- **The Mi-2.** The helicopter was given to the camp free of charge by Ivano-Frankivsk airport in 1998. It no longer flies and is used as a cockpit trainer.
- **The chapel** in the village was consecrated on 6 August 2000. The sources do not say whether it is the one on the airfield.

The sources disagree on the year the camp began: Wikipedia gives 1993, the Firtka article 1997. Whether the airfield is in regular use today is not stated in them.

**How exact the models are.** The buildings were modelled from photographs taken between 2015 and 2021, frames of a Ukraïner video and Esri satellite imagery. Their dimensions are estimated, not measured. The rear of the chapel is not visible in the photographs and is assumed. The rooms seen through the windows and their lights at night are invented.

Sources, in Ukrainian: Wikipedia article on [Lukvytsia](https://uk.wikipedia.org/wiki/%D0%9B%D1%83%D0%BA%D0%B2%D0%B8%D1%86%D1%8F_%28%D1%81%D0%B5%D0%BB%D0%BE%29); [Firtka](https://firtka.if.ua/blog/view/sprava-zhittia-naivishcha-zlitna-smuga) on Stepan Krasilych and the airfield.

## Screenshots

**X-Plane 12**

![Airfield from the air: the farmhouse by the pond, the runway, the chapel and the clubhouse at the edge of the forest](docs/overview.jpg)

| | |
|---|---|
| ![Clubhouse with its veranda, the flag and the windsock](docs/clubhouse.jpg) | ![Wooden chapel with a blue roof and a golden dome](docs/chapel.jpg) |
| ![Mi-2 trainer with the white cabin built around its nose](docs/trainer.jpg) | ![Farmhouse with its long glazed gallery](docs/farmhouse.jpg) |
| ![Striped hangar beside the farmhouse, with the gazebo behind it](docs/hangar.jpg) | ![Chapel and clubhouse seen from the runway](docs/yard.jpg) |
| ![Grass runway seen from the western end](docs/runway.jpg) | ![Farmhouse at night, with lit rooms and the lit gallery](docs/night_farm.jpg) |
| ![Clubhouse at night, with lit windows](docs/night_club.jpg) | |

The ground imagery, the forests, the power lines and the houses around the field are not part of the package.

**MSFS 2024**

![Airfield from the air in MSFS 2024](docs/msfs_overview.jpg)

| | |
|---|---|
| ![Clubhouse with its veranda, the flag and the windsock in MSFS](docs/msfs_clubhouse.jpg) | ![Wooden chapel in MSFS](docs/msfs_chapel.jpg) |
| ![Mi-2 trainer in MSFS](docs/msfs_trainer.jpg) | ![Farmhouse with its glazed gallery in MSFS](docs/msfs_farmhouse.jpg) |
| ![Striped hangar beside the farmhouse in MSFS](docs/msfs_hangar.jpg) | ![Chapel and clubhouse in MSFS](docs/msfs_yard.jpg) |
| ![Farmhouse at night in MSFS](docs/msfs_night_farm.jpg) | ![Clubhouse at night in MSFS](docs/msfs_night_club.jpg) |
| ![Grass runway in MSFS](docs/msfs_runway.jpg) | |

The aircraft by the chapel is not part of the package.

## Install

Download the file for your simulator from the [latest release](https://github.com/501NotImplemented/ZBK6_Lukvytsia_Scenery_Pack/releases/latest).

### X-Plane 12

1. Unpack the `Lukvytsia_Scenery_Pack` folder from `ZBK6_Lukvytsia_XPlane12_<version>.zip` into `X-Plane 12/Custom Scenery`.
2. Install [OpenSceneryX](https://www.opensceneryx.com/), also into `Custom Scenery`. It is needed for the flag.
3. Restart X-Plane and search for **Lukvytsia** or `XUK002A`. In `scenery_packs.ini` keep the airfield above simHeaven, orthophotos and meshes.

### MSFS 2024

1. Unpack the `uaairfields-airport-ukpa` folder from `ZBK6_Lukvytsia_MSFS2024_<version>.zip` into the `Community` folder.
2. Restart the simulator and look for **UKPA** on the map. No libraries are needed.

MSFS 2024 already has this airfield as UKPA, Porohy Airport. The package replaces it and keeps that code.

If you have an older copy of the folder, replace it completely.

## Differences in the MSFS version

The MSFS version is generated from the X-Plane one, so the layout is the same. Some parts cannot be copied as they are:

| In X-Plane | In MSFS |
|---|---|
| OpenSceneryX flag | A flag model made for this package; it does not move in the wind |
| Gazebo of the standard X-Plane library | A similar, smaller gazebo from UA_Airfields_Library in the same place |
| Position from Esri imagery | The whole layout is moved 3.9 m east and 5.5 m south, to match the MSFS imagery |
| Elevation 1793 ft | 1828.3 ft, to match the MSFS terrain |
| Grass surface at the two stands | The natural MSFS grass |
| Open ground under the clubhouse veranda | A paved floor |

Not carried over: a sun lounger and the tracks in the grass. There are no taxi routes for AI and ATC in either version.

## Repository

- `X-Plane 12/Lukvytsia_Scenery_Pack`: the ready pack with its WED project (`earth.wed.xml`)
- `MSFS 2024/ua-airfields-ukpa`: the project for the MSFS 2024 SDK. Build it with `fspackagetool ua-airfields-ukpa.xml`; the built package is in the release only.

## Licence

GNU GPL version 3, see [LICENSE](LICENSE), except the third-party parts listed in [CREDITS.md](CREDITS.md).
