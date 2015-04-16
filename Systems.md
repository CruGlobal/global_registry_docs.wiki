## Overview

All data in the Global Registry is associated with a system. Before you can interact with the Global Registry you must register your system by issuing a request to the administrators. The access_token you receive must be passed in every call to the Global Registry.

There is a list of trusted source IP addresses (`trusted_ips`) associated with each system. API requests that do not come from addresses in this list will be rejected.

## Example API Calls

* [[Get All Systems]]
* [[Get System]]
* [[Update System]]
* [[Reset Access Token]]