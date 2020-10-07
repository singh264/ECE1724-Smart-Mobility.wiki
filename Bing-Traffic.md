### Api doc:
https://docs.microsoft.com/en-us/bingmaps/rest-services/traffic/?redirectedfrom=MSDN

### Steps to demo the api for North York:

1. Create a key before using bing traffic api - https://docs.microsoft.com/en-us/bingmaps/getting-started/bing-maps-dev-center-help/getting-a-bing-maps-key

2. Checkout the North York map - https://www.google.com/maps/place/North+York,+Toronto,+ON/@43.7618767,-79.4554866,12.37z/data=!4m5!3m4!1s0x882b322ec4918c75:0xfb330d877abf7e3d!8m2!3d43.7615377!4d-79.4110794

3. Extract coordinates of points on google map -
https://support.google.com/maps/answer/18539?co=GENIE.Platform%3DDesktop&hl=en

4. Using step 3, extract the bounding box of North York. Bounding box = south latitude (slat), wlon, nlat, elon. My estimate for North York = 43.6893,-79.5595,43.8155,-79.3414.

5. Using key in step 1 + bounding box in step 4, call the bing api for live traffic incidents in north york -
http://dev.virtualearth.net/REST/v1/Traffic/Incidents/43.6893,-79.5595,43.8155,-79.3414?key={your-key}
