# Dashboards

The frontend has an organization summary plus the original's
three dashboards, built over existing backend reads. No
dashboard-specific backend state was invented for them.

![Organization summary with fictional demo data](../assets/images/frontend-summary.png)

*Summary: device and tunnel counters for the organization.
This capture predates real tunnel statistics; the summary now
returns measured running-device counts and tunnel
classification (connected / not connected / pending / unknown)
from stored statistics.*

## Network connectivity

Each device's approval and connection state, its per-interface
link-monitor internet access when reported (unknown is shown as
unknown, never guessed), and the tunnels between devices.

![Network connectivity dashboard](../assets/images/frontend-connectivity.png)

*Connectivity: devices, link-monitor internet access and
tunnels (fictional demo data).*

Healing state is shown here: the backend's statistics
conversion retains healing, WAN-monitoring and health fields
and mirrors healing and router state onto the device document,
so the connectivity view carries a healing column.

## World map

Devices are plotted by their stored coordinates (`[latitude,
longitude]`) on a self-contained equirectangular coordinate plot
with a 30-degree graticule. No third-party tile service is
loaded and no coastline dataset is bundled — none could be
sourced at reasonable size with a clean licence — so the UI
states plainly that it is a coordinate plot. Markers are coloured
by connection state, and devices without valid coordinates are
listed below the plot, never omitted.

![World map dashboard](../assets/images/frontend-world-map.png)

*World map: coordinate plot with connection-state markers;
devices without coordinates are listed below it.*

## Traffic PPS/BPS

Aggregate receive/transmit packet and byte rates across all
devices, from the stored per-device statistics series, aggregated
client-side and drawn as inline SVG charts, with per-tunnel
byte/packet charts beside the interface rates. The agent
reports period deltas of real counters (VPP interface counters
or kernel sysfs statistics); the backend converts them to
rates. Byte rates are labelled **B/s**: the backend's
`rx_bps` / `tx_bps` fields are bytes per second despite their
names, as in the original. Devices whose statistics could not
be read are counted on the screen.

![Traffic PPS/BPS dashboard](../assets/images/frontend-traffic.png)

*Traffic: aggregate receive/transmit rates from stored
statistics (fictional demo data).*
