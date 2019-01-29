/home/ingimar/repos/github-dina/mediaserver-module

Running in Wildfly.

Database mysql on the host-system.

`update media.ADMIN_CONFIG set admin_value = "media" where admin_key="relative_new_stream_url";`

` mysql> select * from ADMIN_CONFIG;`

`+----+-------------+-------------------------+------------------------+`

`| ID | environment | admin_key               | admin_value            |`

`+----+-------------+-------------------------+------------------------+`

`|  1 | development | is_exif                 | false                  |`

`|  2 | development | save_suffix             | false                  |`

`|  3 | development | path_to_files           | /opt/data/media_files/ |`

`|  4 | development | base_url                | MediaServerResteasy    |`

`|  5 | development | mediaserver_host        | 127.0.0.1              |`

`|  6 | development | relative_metadata_url   | media/image            |`

`|  7 | development | relative_stream_url     | media/stream/          |`

`|  8 | development | default_CC_license      | v3.0                   |`

`|  9 | development | relative_new_stream_url | media                  |`

`| 10 | development | mediaserver_client      | 127.0.0.1              |`

`| 11 | development | authorization           | off                    |`

`+----+-------------+-------------------------+------------------------+`
`11 rows in set (0,00 sec)`

