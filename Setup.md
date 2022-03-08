Here is a rough guide on how to set this up *(note that BusyMap was made in 32 hours so please use this only for non-production use)*. Google Cloud is used for the backend. Terraform is also used to easily deploy.

Start by first [downloading the source code from the latest release](https://github.com/kyleawayan/busymap/releases).

# Backend Steps
1. Create and fill terraform/bm.tfvars with this template:

```
project_id = ""
region = ""

bucket_name     = ""
bucket_location = ""

cors_origins = [""]
```
2. Run `terraform apply --var-file "bm.tfvars"`.
3. Create a DZI image of your school's map. A tile size of 512 is recommended and no overlapping is allowed.
4. Upload the DZI to the bucket.
5. Change the link [here](https://github.com/kyleawayan/busymap/blob/4596f1679142a107ccfb5fb6dd6897e6dd3652ee/apps/web/pages/ucmerced.js#L14-L16) to point to your DZI file. If there are glitches using the map, try messing with the `initZoom` value [here](https://github.com/kyleawayan/busymap/blob/1f673f37180505657abb71804a636b4e449b9324/apps/web/pages/ucmerced.js#L87).

# PostgreSQL Configuration
1. Connect to your PostgreSQL instance created with Terraform.
2. Create tables:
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
You will have to create entries manually for the `buildings` and `locations` tables. The `data` table will be filled in by the Bluetooth Receiver.

# Bluetooth Receiver (Raspberry Pi)
Supply the environment variables needed for [`node-postgres`](https://node-postgres.com/features/connecting) and run `receiver/index.js` as root (root needed for bluetooth access) then add the location ID as the argument:
```sh
sudo node index.js 0
```
An `.env` file may be used also for environment variables.