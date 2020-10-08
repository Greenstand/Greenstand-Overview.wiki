
# Creating entity records for new planters

Planter records are created in the _planter_ table each time a new planter identifier (email or phone number) is used to log into the app.  Every planter record needs to be linked to an existing or newly created 'entity' record with person type.  Often this needs to be done when planters belonging to a particular planting organizing join the platform, and need to be connected to their parent organization.

1. Check in entity table to existing entity with matching identifier used by planter record


creation of new entity records (person type) for linking to planter records (person_id foreign key)
11:42
2. connecting new person records to correct parent organization by inserting into entity_relationship table





11:42
3. Creating new admin_role descriptions when necessary