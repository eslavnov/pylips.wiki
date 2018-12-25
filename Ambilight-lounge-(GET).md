# REST API Method: GET ambilight/lounge
Returns the ambilight color settings for LOUNGE mode - no idea what this is.
## URL
http://ip-address:1926/6/ambilight/lounge
## Format
json
## HTTP Method
GET
## Response
This resource returns a JSON object with key/value pairs. See the JSON example for how these key/value pairs are returned.

### Keys
* color (object): An object containing color settings:
  * hue (integer number)
  * saturation (integer number)
  * brightness (integer number)
* colordelta (object): An object containing color delta (?) settings:
  * hue (integer number)
  * saturation (integer number)
  * brightness (integer number)
* speed (integer number): Unknown (?)
* mode (string): Unknown (?)
### JSON example
`{"color":{"hue":155,"saturation":240,"brightness":180},"colordelta":{"hue":20,"saturation":25,"brightness":100},"speed":45,"mode":"Default"}`