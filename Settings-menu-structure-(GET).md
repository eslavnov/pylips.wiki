# REST API Method: GET menuitems/settings/structure
Returns the menu items and options. Lots of values to explore here: for example, one of the nodes turns on/off Ambilight + hue.
## URL
**Android TVs**:

http://ip-address:1926/6/menuitems/settings/structure

## Format
json
## HTTP Method
GET
## Response
This resource returns a JSON object with key/value pairs. See the JSON example for how these key/value pairs are returned.

### Keys
No official documentation is available. 
* node_id (integer number) is important since we can get additional info by referencing this id [here](https://github.com/eslavnov/pylips/wiki/Menu-settings-(POST)) and change some settings [here](https://github.com/eslavnov/pylips/wiki/Menu-settings-update-(POST)).
### JSON example
`{"node":{"node_id":2131230748,
      "type":"PARENT_NODE",
      "string_id":"org.droidtv.ui.strings.R.string.MAIN_VB_SETUP",
      "context":"Setup_Menu",
      "data":{"nodes":[{ "node_id":2131230774,
                                 "context":"ambilight_hue_off",
                                 "data":{},
                                 "type":"TOGGLE_NODE"},{...}]}}}`                                               