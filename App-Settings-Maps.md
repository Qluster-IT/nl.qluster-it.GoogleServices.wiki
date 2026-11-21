[Home](Home) / [App settings](App-Settings)

# Google Maps setup

You need a Google Cloud project linked to an active billing account and a dedicated Maps API key. Maps does not use the cloud service-account JSON, Translate project ID or YouTube API key.

![The actual Google Maps settings and API requirements](https://raw.githubusercontent.com/wiki/Qluster-IT/nl.qluster-it.GoogleServices/images/maps-api-choices-browser.png)

*The actual Google Maps settings and API requirements. Credential fields were cleared from this view for privacy.*

## Set up the key

1. In [Google Cloud Console](https://console.cloud.google.com/), select your project and link billing. Accept Maps Platform terms if Google asks.
2. In **APIs & Services → Library**, enable **Routes API**. Also enable **Places API (New)** if you want address suggestions, and **Maps Static API** if you want route images.
3. In **APIs & Services → Credentials**, create a dedicated API key. Under **API restrictions**, allow the enabled APIs needed above. Do not use website (HTTP referrer) restrictions: Homey makes server-side requests. If using IP restrictions, allow Homey's public outbound IP, not its local address. See [Google's key guidance](https://developers.google.com/maps/api-security-best-practices).
4. Open **Apps → Google Services → Settings → Google Maps** in Homey. Enter the key in **Maps API key**. If you only need numeric estimates, turn off both options below. Select **Save settings**.

After saving, use **Test Routes API** to check route estimates. **Test address suggestions (optional)** and **Test route images (optional)** each make a separate sample request; run them only if you enabled and plan to use those APIs. The checks use saved settings and may count toward quota or incur charges.

## Image options

- **Enable route images** (on by default): allows saved Maps devices to fetch an image when Homey wants to display it after a refresh. Without this option, route estimates still work.

![Enable route images checked in Google Services, with help on when images are requested and possible charges](https://raw.githubusercontent.com/wiki/Qluster-IT/nl.qluster-it.GoogleServices/images/maps-image-option.png)

*Homey Pro (2023), Light mode: after a saved-route refresh, Homey requests the image only when needed and reuses it until the next refresh. Image requests can incur charges.*

- **Enable traffic colors on route images** (on by default): applies on the next saved driving-route refresh when the app and device both allow images and traffic colors. Green means normal traffic, orange means slow, and red means a jam where Google supplies traffic data. Traffic colors on a route request use the Routes Enterprise tier. Turning them off does not turn off traffic-aware driving estimates or the device's estimated traffic delay.

## Usage and cost

Homey does not refresh routes automatically. Choose a sensible frequency if you schedule a Flow: each new estimate can use quota or incur charges. Address suggestions and images are separate requests. Google sets the current [pricing and allowances](https://developers.google.com/maps/billing-and-pricing/pricing), which can vary by request and billing region. Review your usage and consider [Google Cloud budget alerts](https://cloud.google.com/billing/docs/how-to/budgets) (an alert is not a spending cap).

For a first check without adding a device, [compare a fresh estimate](Maps-Examples#compare-a-fresh-estimate) using public coordinates. To use the one-off action tokens, view saved readings or see an optional image, [add a Maps device](Device-Maps#add-a-saved-route).
