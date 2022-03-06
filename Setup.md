This is a work in progress page. Google Cloud is used for the backend. Terraform is also used to easily deploy.

# Backend Steps
1. Fill terraform/bm.tfvars with this template:

```
project_id = ""
region = ""

bucket_name     = ""
bucket_location = ""

cors_origins = [""]
```
2. Run `terraform apply --var-file "bm.tfvars"`.
3. Create a DZI of your school's map. A tile size of 512 is recommended and no overlapping is allowed.
4. Upload the DZI to the bucket.

# PostgreSQL Configuration
1. Create tables:
```sql
create table buildings
(
	id serial,
	name varchar not null,
	coord_x float8 not null,
	coord_y float8 not null
);

create unique index buildings_id_uindex
	on buildings (id);

alter table buildings
	add constraint buildings_pk
		primary key (id);

create table locations
(
	id serial,
	roomName varchar not null,
	"desc" varchar,
	building_id int not null;

create unique index locations_id_uindex
	on locations (id);

alter table locations
	add constraint locations_pk
		primary key (id);

create table data
(
	date timestamptz not null,
	value int not null,
	location_id int not null
);
```

# Bluetooth Receiver (Raspberry Pi)
Supply the environment variables needed for [`node-postgres`](https://node-postgres.com/features/connecting) and run `receiver/index.js` as root (root needed for bluetooth access) then add the location ID as the argument:
```sh
sudo node index.js 0
```
An `.env` file may be used also for environment variables.