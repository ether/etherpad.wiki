This was posted to the mailing list by Daniel Reeves.  The script was actually written by Rob Felty.

The following script will extract the full list of public pads sorted by number of revisions:

Remark: The script does not show new pads (where nothing is written on)

```js
mysql -u USER -pPSW etherpad_lite -e 'select store.key from store' \
   | grep -Eo '^pad:[^:]+' \
   | sed -e 's/pad://' \
   | sort \
   | uniq -c \
   | sort -rn \
   | awk '{if ($1!="2") {print $2 }}'
```

or even simpler (here also the new pads are shown):

```sql
select distinct substring(store.key,5,locate(":",store.key,5)-5) as "pads" from store where store.key like "pad:%"
```

sqlite3:

```bash
#!/bin/bash
sqlite3 ./pad.db 'select store.key from store' \
   | grep -Eo '^pad:[^:]+' \
   | sed -e 's/pad://' \
   | sort \
   | uniq -c \
   | sort -rn \
   | awk '{if ($1!="2") {print $2 }}'
```

PostgreSQL:

```sql
create or replace view v_pads as select substring(key from 'pad:(.*):revs:0') as name from store where key ~ 'pad:.*:revs:0' order by key;
select * from v_pads;
```

-----

Alternatively you can use [Etherpad API](https://etherpad.org/doc/latest/#index_http_api).

```bash
ETHERPAD_HOST='https://pad.example.com'
ETHERPAD_API_KEY='...' # can be found in APIKEY.txt file in the Etherpad installation directory
ETHERPAD_API_VERSION='...' # can be found via https://pad.example.com/api
LIST_PADS_URL="${ETHERPAD_HOST}/api/${ETHERPAD_API_VERSION}/listAllPads?apikey=${ETHERPAD_API_KEY}"

curl -s -X GET "${LIST_PADS_URL}" | jq -r '.data.padIDs[]'
```