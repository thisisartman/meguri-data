# Licences

This repository holds data, not code, and different parts come from different places.

## Maps and place positions: ODbL

The offline maps (`JP-<code>-map.pmtiles`) and most place positions in the catalogue are built from OpenStreetMap data.

© OpenStreetMap contributors. Available under the [Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/). See [openstreetmap.org/copyright](https://www.openstreetmap.org/copyright).

If you use or share these files, please credit "© OpenStreetMap contributors" and keep any changed versions under the ODbL.

## Catalogue

The catalogue files (`JP-<code>-<type>.csv.gz`) list publicly announced facts: which cards, stamps and tags exist, where they are handed out, and when. They were compiled from the public pages of prefectures and cities, prefectural shrine associations and temple groups, the Ministry of Land, Infrastructure, Transport and Tourism (dam cards and roadside stations; 出典：国土交通省ウェブサイト), JR East and the GKP manhole card listings.

Rows don't name a source each: this list credits all of them.

Each row's `availability` says whether an official list confirms that the card, stamp or tag is handed out there (`confirmed`) or not yet (`unconfirmed`).

Pictures of cards and stamps are not included here. They belong to their owners.

## The Meguri app

The app's own code is in [thisisartman/Meguri](https://github.com/thisisartman/Meguri) under the MIT licence.
