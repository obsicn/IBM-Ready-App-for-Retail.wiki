 curl -u [username] -d summit_db.json -X POST https://[username].cloudant.com/[databaseName]/_bulk_docs -H "Content-Type:application/json"

should be

 curl -u [username] -d @summit_db.json -X POST https://[username].cloudant.com/[databaseName]/_bulk_docs -H "Content-Type:application/json"