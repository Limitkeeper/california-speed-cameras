# California traffic camera locations

Traffic-enforcement camera locations in California cities (speed, red-light, stop-sign, and bus-lane cameras), compiled by [Limit Keeper](https://limitkeeper.com/?ct=github) from city and agency sources. One row per location, with its status, the dates the city has published and the source. Data as of 2026-12-17.

| City | Locations | Status on 2026-12-17 | Page |
|---|---|---|---|
| Los Angeles | 140 | Citations live: 15, Warnings live: 64, Under construction: 61 | https://limitkeeper.com/los-angeles/ |
| San Jose | 33 | Not yet confirmed: 33 | https://limitkeeper.com/san-jose/ |
| Oakland | 18 | Citations live: 18 | https://limitkeeper.com/oakland/ |
| Long Beach | 18 | Citations live: 16, Warnings live: 2 | https://limitkeeper.com/long-beach/ |
| Malibu | 6 | Under construction: 6 | https://limitkeeper.com/malibu/ |
| Culver City | 12 | Citations live: 12 | https://limitkeeper.com/culver-city/ |
| Beverly Hills | 10 | Citations live: 10 | https://limitkeeper.com/beverly-hills/ |
| Santa Monica | 4 | Citations live: 4 | https://limitkeeper.com/santa-monica/ |

Status words: "Citations live" means the city or agency mails citations or violation notices with a penalty for violations recorded at that location; "Warnings live" means warning notices only, with no penalty; "Under construction" means announced or being installed, with no notices mailed yet; "Not yet confirmed" means the city's program has started but the city has not published which locations are operating. A `date_note` of "reported" marks a date from a news report; "city date not final" marks a date the city has announced but not yet fixed.

## Files

`data/<city>.csv` and `data/<city>.json` hold the same rows. Each JSON file wraps its rows in an object with `dataset`, `city`, `city_name`, `data_as_of`, `status_as_of`, `license`, `page`, `excluded_rows` (locations left out, see SOURCES.md) and `rows`. Columns: `location_id` (one or more ids, space-separated, for a location the city lists in several segments; in JSON, `location_ids`, an array), `city`, `camera_type`, `street`, `from_street`, `to_street`, `near_street`, `direction`, `speed_limit_mph`, `status`, `status_as_of` (the day the status was computed), `warning_from`, `citing_from` (YYYY-MM-DD, or YYYY-MM or YYYY when the source gave only a month or a year), `dates_by_direction`, `date_note`, `source_tier` (official / reported), `source_url`, `reported_source_url`, `last_checked` (the day the row was last changed or confirmed against its source), `latitude`, `longitude`.

Coordinates are given only where they are the source's own point. Street lines on the limitkeeper.com maps use OpenStreetMap data and are not part of this dataset.

Not in this dataset yet: San Francisco, Glendale, West Hollywood, Montebello, Commerce, Hawthorne, and some Los Angeles locations (see SOURCES.md).

## How to cite

Limit Keeper. *California traffic camera locations*, data as of 2026-12-17. https://github.com/limitkeeper/california-speed-cameras. Licensed CC BY 4.0.

## Licence

The compilation (selection, structure and status fields) is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) (full text in LICENSE). Each source keeps its own terms; see SOURCES.md.

Attribution: "Limit Keeper, California traffic camera locations" with a link to this repository.

## The app

The [Limit Keeper iPhone app](https://apps.apple.com/us/app/limit-keeper-speed-cameras/id6827468528?pt=129085314&ct=github-readme&mt=8) uses this data to announce live camera zones while you drive, in the cities the app covers.

## Disclaimer

Limit Keeper is independent and not affiliated with any city or agency. The data is provided as is and can be incomplete or out of date. Not legal advice: check the source linked on each row before you rely on a date.
