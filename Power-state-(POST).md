# REST API Method: POST powerstate
Turns TV 'On' and 'Off'.
## URL
http://ip-address:1926/6/powerstate
## Format
json
## HTTP Method
POST
## Upload data
This resource accepts a JSON object with key/value pairs. It is allowed to send an object containing only the key/value pairs that need to be changed. See the JSON example for how these key/value pairs are passed.
### Keys
* powerstate (string): TV's power state ('On'/'Off')
### JSON example
`{"powerstate": "Off"}`
