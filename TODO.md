# TODO: Add Contact, Email, and Phone Fields to User Database

## Steps to Complete
- [x] Update db_schema.sql to add 'phone' VARCHAR(20) and 'contact' TEXT columns to the users table.
- [x] Update models/User.php to include $phone and $contact properties, and modify the create() method to insert these fields.
- [x] Update controllers/AuthController.php to accept and validate phone and contact in the register method.
- [x] Execute the updated SQL script to alter the database table.
- [ ] Test the registration API with the new fields to ensure data is saved and retrievable.
