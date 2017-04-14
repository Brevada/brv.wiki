## NOTE: This is being phased out in favour of the Permissions class which will eventually make use of a Permissions table.

Account permissions are stored in a TINYINT column in the [`accounts`](https://github.com/RobbieGoldfarb/brv/wiki/Database#accounts) table.

### Decimal - Rule
* 1 - User can login
* 2 - User can view connected store
* 3 - User can edit connected store
* _dec. 4 - 79 is reserved._
* 80 - User can view connected company
* 81 - User can edit company's stores
* **82 - User can edit company [DEFAULT]**
* _dec. 83 - 252 is reserved._
* 253 - User can view data in back-end system
* 254 - User can edit data in back-end system
* 255 - User is full administrator

CONSTANTS denoting each permission level is located in the class framework/classes/Permissions.php:

	const LOGIN_ACCESS = 1;
	const VIEW_STORE = 2;
	const MODIFY_STORE = 3;
	const VIEW_COMPANY = 80;
	const MODIFY_COMPANY_STORES = 81;
	const MODIFY_COMPANY = 82; /* Default. */
	const VIEW_ADMIN = 253;
	const EDIT_ADMIN = 254;
	const FULL_ADMIN = 255;