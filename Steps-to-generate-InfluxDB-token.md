* Read doc here: https://docs.influxdata.com/influxdb/v1.8/administration/authentication_and_authorization/#authenticate-using-jwt-tokens
* Find or define  the `shared-secret` value in the config file `influxdb-etc/influxdb.conf`
  * [[https://github.com/darshank15/GSoC_2020_FOSSOlogy/blob/master/docs/architecture-docs/Screenshot%20from%202020-08-25%2011-40-44.png]]
* Create a Unix timestamp: Either use `date "+%s" -d "2020/12/22"` or https://www.unixtimestamp.com/
* Generate token here: https://jwt.io/
* Write, in the data block, replace admin and timestamp
       ```
       {
            "username": "admin",
            "exp": 1607731200
       }
       ```
* Paste the shared secret in the VERIFY SIGNATURE block
* Copy the Token from the left box
* Test the token with: `curl -XPOST "localhost:8086/query?db=fossology_db"  -H 'Authorization: Bearer <token>' --data-urlencode 'q=show MEASUREMENTS'`