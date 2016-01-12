#Systems
Documentation coming soon!

All data in the Global Registry is associated with a system. Before you can interact with the Global Registry you must register your system.

##Access Tokens
Each system has its own access token - which is passed in every call to the Global Registry. If you believe that your access token has been compromised, you should reset it immediately on the systems page of this website. You can also reset your key using the API.

##Multiple Systems
Every ministry/country will have several different systems where their data is being hosted. You should register each system separately and register and use the approriate access token when submitting data. If you operate a multi-portal site (like Wordpress.org or Drupal), each portal should use its own token.

##Root Systems
Root systems have elevated permissions with Global Registry. These should not be used for regular data entry.
Identifying Systems
When returning data from other systems (using the owned_by filter), every piece of data is marked with a system_id. You can identify these systems using the systems endpoint, or by looking them up on the systems page of this website.

##Trusted Systems
You can provide a list of systems that you trust, to the systems api. This can be used in the Single Best Record to filter or prioritise values from these systems.
