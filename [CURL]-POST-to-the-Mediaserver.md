# Posting to the Mediaserver 

# must be https - otherwise complains about 'fileData'-
`curl -L -H "Accept: application/json" -H "Content-type: application/json" -X POST -d @picapica-fly.vegadare-test.b64 https://api.nrm.se/MediaServerResteasy/media`
