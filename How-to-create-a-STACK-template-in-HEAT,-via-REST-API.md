### Connect to Identity service and acquire a token

| Attribute  | Value |
| ------------- | ------------- |
| URL | https:// `*IP*`/v2.0/tokens |
| METHOD | POST |
| Body | https://github.com/kspviswa/openstack-heat-templates/blob/master/identity-create-token.json |
 
From the response, please take a note of _`"id": "XXXXXXXX"`._

### Connect to HEAT service and issue a post request

| Attribute  | Value |
| ------------- | ------------- |
| URL | https:// `*IP*` /v1/ `*Project ID*` /stacks |
| METHOD | POST |
| HEADER | `X-Auth-Token` : `* Put the value that you got from above step *` |
| Body | https://github.com/kspviswa/openstack-heat-templates/blob/master/create-simple-nova-server-rest.json |