# Ancient Venice Interactive Tour

## Run locally

Requires Python 3.9 or newer; there are no Python packages to install.

1. Open a terminal in this folder.
2. Run `python server.py` (on Windows, `py server.py` also works).
3. Visit `http://127.0.0.1:8000`.

If the server reports that port 8000 is already in use, stop the other server with **Ctrl+C** in its terminal or use the browser tab that is already open.

## Route Builder

Plan an ordered walking route with a start, destination, and up to three stops. Landmark stops and civic-number addresses can be mixed; address search uses the seven district datasets in `data/civici.json`. Current location can replace the route start. Civic addresses are not available across every lagoon island, and step-free access is not verified for them. Walking directions use the configured Valhalla routing service; ferry legs include a link to current ACTV schedules. After building a route, Near Me can show selected preference matches within the chosen distance of the route. Lagoon Archaeology includes both GNA and the existing archaeology records, with source filters in Route Builder preferences and the Data view.

## Online Website

Go to `https://ancient.veniceprojectcenter.org/`

**Maybe older version than a local host**