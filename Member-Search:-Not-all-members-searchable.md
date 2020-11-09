* Problem is that the naiwe_wpmu.wp_bp_xprofile_data table is empty for new users. Once they fill in their Extended Profile, they are searchable.
* Only 201 were searchable. And 143 were not. We found that simply filling in the "Name" column in the Extended profile the members became searchable.
* The wp_bp_xprofile_data.field_id=1 is the name field. So, inserting a new row with field_id=1, user_id=(the member's id from wp_user), and the value=(the member's display_name from wp_user) would "prime" the Extended Profile and make the members Extended Profile searchable.
* Derek and I created a script...
```sql
insert into wp_bp_xprofile_data (field_id, user_id, value, last_updated)
(select 1, id, wp_users.display_name, CURRENT_DATE from wp_users 
where wp_users.id not in 
(select wp_users.id from wp_users, wp_bp_xprofile_data, wp_bp_xprofile_fields
where wp_bp_xprofile_data.field_id = wp_bp_xprofile_fields.id
and wp_users.id = user_id
and field_id = 1)
)
; 
```

* We ran this script standalone to make all users searchable. 
* We also updated the cron.sh job (daily job) to run the script above so that all future new members will have their Extended Profile Name set making them searchable as well within 24 hours of creating a new account.