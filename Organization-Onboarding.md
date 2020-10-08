
## Creating entity records for new planters

Planter records are created in the _planter_ table each time a new planter identifier (email or phone number) is used to log into the app.  Every planter record needs to be linked to an existing or newly created _entity_ record with person type.  Often this needs to be done when planters belonging to a particular planting organizing join the platform, and need to be connected to their parent organization.

1. Check in _entity_ table for existing _entity_ with matching identifier used by planter record
2. If not matching entity exists, create new entity 
  * Use type = 'p' for 'person'
  * copy first name, last name, and email or phone number from _planter_ record
3. Assign _planter.person_id_ to the id of this entity


## Connecting new person records to correct parent organization by inserting into entity_relationship table
The entity_relationship table stores organizational hierarchies used by various systems.  We want to assign a given entity to the correct parent organization by creating a record in this table.

1. Find id of child entity (for instance a planter)
2. Find id of parent entity (this will be identified on a per planter basis by operations team or special data about the planter records)
3. Insert new record into _entity_relationship_ table
  * _type_ will be indicated by operations team.  type describes a group of hierarchical relationships and must be shared between all records describing a hierarchy to link the tiers in that particularly organizational structure.
  * _role_ is the particular role of the child with respect to the parent for each entry in _entity_relationship_


## Creating new admin_role descriptions when necessary
The _admin_role_ table gives admin users different kinds of access to features and data in the admin panel.  Features are controlled by named policies that are assigned to the role in the _policies_ JSON field.  This field also has an optional _organization_ key that is used to restrict access to just data belonging to extended child relationships to the organization id.  The organization id is the entity id (primary key of entity table) for the organization corresponding to the role.

The following JSON policy enables four data access methods and filters that access for only a single organization.
```
{
  "policies":[
      {"name":"list_tree","description":"Can view trees"},
      {"name":"approve_tree","description":"Can approve/reject trees"},
      {"name":"list_planter","description":"Can view planters"},
      {"name":"manage_planter","description":"Can modify planter information"}
  ],
  "organization":{"name":"$organization_entity_name","id":$organization_entity_id}}
```


