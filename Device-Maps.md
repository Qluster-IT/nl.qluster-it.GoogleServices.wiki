[Home](Home) / [Devices](Devices)

# Maps

Save a regular trip, refresh it when you need an estimate and view the result on a Homey device. To keep the saved trip unchanged, select the device's [one-off action](Device-Maps-Flowcards-Actions-maps-calculate-route). If you only need to compare a fresh estimate to a limit, the [app condition](Flows-Conditions-maps-trip-takes-longer) needs no device.

- [Add a saved route](#add-a-saved-route)
- [Device settings](#device-settings)
- [Readings and route image](#readings-and-route-image)
- [Calculate when to leave](#calculate-when-to-leave)
- [Change a saved route](#change-a-saved-route)

## Add a saved route

1. Complete [Google Maps setup](App-Settings-Maps).
2. Choose **Add device → Google Services → Maps**. In **Set up your Maps route**, set **Origin** and **Destination**. Select a Google suggestion, or choose **Use typed address** for a full address or `latitude, longitude`. You can use Homey's location for either endpoint instead. This uses the location set on Homey, not your phone or car's live location. Coordinates are sent to Google when you refresh.
3. Choose **Travel mode**: **Driving (with traffic)** (default), **Public transit**, **Walking** or **Cycling**. Leave the image options on only if you want them and have configured the necessary APIs. Select **Continue**, then add the listed device.
4. Open your device and press **Refresh route**. Check travel time, distance and **Last refreshed**. To see the image, open the device's **Google Maps route** camera image.

![Google Services Flow card example: Add a saved route](https://raw.githubusercontent.com/wiki/Qluster-IT/nl.qluster-it.GoogleServices/images/maps-device-browser.png)

## Device settings

| Setting | Default and effect |
| --- | --- |
| **Origin** / **Destination** | Empty until configured. Enter an address or decimal coordinates. Latitude must be −90 to 90 and longitude −180 to 180. |
| **Use Homey's location as origin** / **Use Homey's location as destination** | Off. When enabled for an endpoint, Homey's coordinates override the address there. |
| **Travel mode** | Driving (with traffic). Google may not offer every mode for every trip. |
| **Show route image** | On. Also requires the app-wide image option and Maps Static API. |
| **Show traffic on route images** | On. Applies to driving images when both app and device allow traffic colors. See [cost and options](App-Settings-Maps#image-options). |
| **Arrive by** | Empty by default. Enter `YYYY-MM-DD HH:mm` in Homey's time zone to calculate a leave-by time. |
| **Departure buffer (minutes)** | `0` by default; extra time to allow before the arrival deadline. |

## Readings and route image

- **Google Maps travel time:** minutes rounded to one decimal place; **Google Maps distance:** kilometers rounded to two.
- **Google Maps estimated arrival:** estimated time at the request plus Google's duration, shown in Homey's time zone. The refreshed trigger supplies an ISO 8601 timestamp in UTC instead.
- **Estimated traffic delay:** for driving, the difference between the estimate and Google's traffic-free baseline, rounded to one decimal place and never negative. It is blank when Google does not supply a usable traffic-aware comparison. The reading does not need traffic colors.
- **Last refreshed:** date and time of the last successful refresh, in Homey's time zone.
- **Leave by:** arrival deadline minus the latest successful travel-time estimate and departure buffer, rounded down to a minute. It is blank until both a valid deadline and an estimate are available.

The app does not poll. Refresh with the device button or [the saved-route action](Device-Maps-Flowcards-Actions-maps-refresh-route). If a calculation fails, prior readings can still be present; check the timestamp or use the error branch. A successful calculation does not guarantee an image. Homey asks for the image when needed, then reuses it until the next refresh; if the request fails, refresh to retry. An image without traffic data or with a route too detailed to color can show a blue route. Turning off images in app settings blocks image requests; refresh after changing image options.

## Calculate when to leave

![Illustration of the Maps Leave by calculation](https://raw.githubusercontent.com/wiki/Qluster-IT/nl.qluster-it.GoogleServices/images/maps-leave-by.svg)

*Illustration, not a Homey screenshot: Leave by subtracts the latest route estimate and the buffer from Arrive by.*

Set **Arrive by** in **Advanced Settings** using the 24-hour format `YYYY-MM-DD HH:mm`, in Homey's time zone. Set **Departure buffer (minutes)** if you want extra time beyond the estimate. The calculation uses the most recent successful route duration, not a traffic prediction for the planned departure time. Changing the deadline or buffer does not make another Google request; refresh the route to update the estimate.

If **Leave by** stays blank, check that the arrival time is a real, unambiguous local date and that the device has a successful route estimate. A time skipped or repeated during a daylight-saving clock change cannot be resolved automatically. Clear **Arrive by** to hide the reading.

## Change a saved route

![The actual Maps Repair form with addresses cleared from this view for privacy](https://raw.githubusercontent.com/wiki/Qluster-IT/nl.qluster-it.GoogleServices/images/maps-repair-browser.png)

*The actual Maps Repair form with addresses cleared from this view for privacy.*

Open the device's **Repair** screen to choose new suggestions or type addresses, then select **Save route settings**. In **Advanced Settings** you can enter addresses and coordinates directly; don't paste a place ID there. If Repair cannot recover a previously saved location, enter or select it again. Changing endpoints, location switches, mode or the device image toggle can clear the existing readings. For a traffic-color-only change, the new option applies on the next refresh. Press **Refresh route** and check **Last refreshed**.

Next: [check a saved trip with a Flow](Maps-Examples#check-a-saved-trip) or browse [Maps Flowcards](Device-Maps-Flowcards).
