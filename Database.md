PHP MySQLi is used to connect to a MySQL database. The connection occurs in [framework/classes/Database.php](https://github.com/RobbieGoldfarb/brv/blob/master/framework/classes/Database.php).

# Table Specifications
* ENGINE = InnoDB
* Most tables require an `id INT(11) NOT NULL AUTO_INCREMENT`
* Table names are lowercase; whitespace is denoted by an underscore.
* Column names are camel-cased (starting with an uppercase), with the exception of `id`.

# Tables
_*_ The schema reflects the latest development branches, including in-progress pull requests.

### tablets
Connects physical tablets with a user.

	CREATE TABLE IF NOT EXISTS `tablets` (
	  `id` INT(11) NOT NULL AUTO_INCREMENT,
	  `SerialCode` VARCHAR(80) NOT NULL UNIQUE,
	  `StoreID` INT(11) NULL,
	  `Status` VARCHAR(50) NOT NULL DEFAULT '',
	  `OnlineSince` INT(11) NULL,
	  `IPAddress` VARCHAR(45) NULL,
	  `BatteryPercent` FLOAT(5,2) NULL,
	  `BatteryPluggedIn` BIT(1) NULL,
	  `PositionLatitude` DECIMAL(18,12) NULL,
	  `PositionLongitude` DECIMAL(18,12) NULL,
	  `PositionTimestamp` INT(11) NULL,
	  `StoredDataCount` INT(11) NULL DEFAULT 0,
	  `DeviceVersion` VARCHAR(30) NULL,
	  `DeviceModel` VARCHAR(50) NULL,
	  PRIMARY KEY (`id`),
	  FOREIGN KEY (`StoreID`) REFERENCES stores(`id`)
		ON DELETE CASCADE
		ON UPDATE CASCADE
	) ENGINE=InnoDB;

### tablet_commands

	CREATE TABLE `tablet_commands` (
		`id` INT(11) AUTO_INCREMENT,
		`TabletID` INT(11) NOT NULL,
		`DateIssued` INT(11) NOT NULL,
		`Command` VARCHAR(100) NOT NULL,
		`Received` BIT NOT NULL DEFAULT 0,
		PRIMARY KEY (`id`),
		FOREIGN KEY (`TabletID`) REFERENCES tablets(`id`)
			ON DELETE CASCADE
			ON UPDATE CASCADE
	) ENGINE=InnoDB;

### device_request_tokens

	CREATE TABLE `device_request_tokens` (
		`StoreID` INT(11) NOT NULL,
		`RequestToken` VARCHAR(128) PRIMARY KEY,
		`ExpiryDate` INT(11) NOT NULL,
		FOREIGN KEY (`storeID`) REFERENCES stores(`id`)
			ON UPDATE CASCADE
			ON DELETE CASCADE
	) ENGINE=InnoDB;

### device_authorization

	CREATE TABLE `device_authorization` (
		`AccessToken` VARCHAR(128) PRIMARY KEY,
		`DeviceUUID` VARCHAR(128) NOT NULL,
		`ExpiryDate` INT(11) NOT NULL
	) ENGINE=InnoDB;

### dashboard_settings
_Not in use._ Table associated with `dashboard`. Can be used to store store and dashboard specific settings.

	CREATE TABLE IF NOT EXISTS `dashboard_settings` (
	  `id` INT(11) NOT NULL AUTO_INCREMENT,
	  PRIMARY KEY (`id`)
	) ENGINE=InnoDB;

### dashboard

	CREATE TABLE IF NOT EXISTS `dashboard` (
	   `id` INT(11) NOT NULL AUTO_INCREMENT,
	   `StoreID` INT(11) NULL,
	   `SettingsID` INT(11) NULL,
	   PRIMARY KEY (`id`),
	   FOREIGN KEY (`SettingsID`) REFERENCES dashboard_settings(`id`)
		 ON DELETE CASCADE
		 ON UPDATE CASCADE,
	   FOREIGN KEY (`StoreID`) REFERENCES stores(`id`)
		 ON DELETE CASCADE
		 ON UPDATE CASCADE
	) ENGINE=InnoDB;

### aspect_type
Types of possible aspects from which users can choose.

	CREATE TABLE IF NOT EXISTS `aspect_type` (
	  `id` INT(11) NOT NULL AUTO_INCREMENT,
	  `Title` VARCHAR(50) NULL DEFAULT '',
	  `Description` VARCHAR(200) NULL,
	  `CompanyID` INT(11) NULL,
	  PRIMARY KEY (`id`),
	   FOREIGN KEY (`CompanyID`) REFERENCES companies(`id`)
		 ON DELETE SET NULL
		 ON UPDATE CASCADE
	) ENGINE=InnoDB;

### aspects
Individual aspect information.

	CREATE TABLE IF NOT EXISTS `aspects` (
	  `id` INT(11) NOT NULL AUTO_INCREMENT,
	  `StoreID` INT(11) NULL,
	  `AspectTypeID` INT(11) NULL,
	  `Description` VARCHAR(200) NULL DEFAULT '',
	  `Active` BIT NULL DEFAULT 1,
	  PRIMARY KEY (`id`),
	  FOREIGN KEY (`StoreID`) REFERENCES stores(`id`)
		ON DELETE SET NULL
		ON UPDATE CASCADE,
	  FOREIGN KEY (`AspectTypeID`) REFERENCES aspect_type(`id`)
		ON DELETE SET NULL
		ON UPDATE CASCADE
	) ENGINE=InnoDB;

### user_agents
Used by a few tables. Stores UserAgent data (can be a long string).

	CREATE TABLE IF NOT EXISTS `user_agents` (
	  `id` INT(11) NOT NULL AUTO_INCREMENT,
	  `UserAgent` TEXT NULL,
	  `TabletID` INT(11) NULL,
	  PRIMARY KEY (`id`),
	  FOREIGN KEY (`TabletID`) REFERENCES tablets(`id`)
		ON DELETE SET NULL
		ON UPDATE CASCADE
	) ENGINE=InnoDB;

### feedback_text
_Not in use._ Stores comments made by user submitting feedback.

	CREATE TABLE IF NOT EXISTS `feedback_text` (
	  `id` INT(11) NOT NULL AUTO_INCREMENT,
	  `FeedbackText` TEXT NULL,
	  PRIMARY KEY (`id`)
	) ENGINE=InnoDB;

### feedback
Individual ratings made by users. Associated with an `aspect`.

	CREATE TABLE `feedback` (
	  `id` INT(11) NOT NULL AUTO_INCREMENT,
	  `AspectID` INT(11) NULL,
	  `Date` DATETIME NULL,
	  `FeedbackTextID` INT(11) NULL,
	  `Rating` FLOAT(5,2) NULL DEFAULT -1,
	  `IPAddress` VARCHAR(45) NULL,
	  `UserAgentID` INT(11) NULL,
	  `LocationID` INT(11) NULL,
	  `SessionCode` VARCHAR(100) NULL,
	  PRIMARY KEY (`id`),
	  FOREIGN KEY (`AspectID`) REFERENCES aspects(`id`)
		ON DELETE SET NULL
		ON UPDATE CASCADE,
	  FOREIGN KEY (`FeedbackTextID`) REFERENCES feedback_text(`id`)
		ON DELETE CASCADE
		ON UPDATE CASCADE,
	  FOREIGN KEY (`UserAgentID`) REFERENCES user_agents(`id`)
		ON DELETE SET NULL
		ON UPDATE CASCADE,
	  FOREIGN KEY (`LocationID`) REFERENCES locations(`id`)
		ON DELETE SET NULL
		ON UPDATE CASCADE
	) ENGINE=InnoDB;

### subscriptions
Subscribed user information. `UniqueCode`, although currently unused, will be referenced by the unsubscribe system.

	CREATE TABLE `subscriptions` (
	  `id` INT(11) NOT NULL AUTO_INCREMENT,
	  `StoreID` INT(11) NULL,
	  `Date` DATETIME NULL,
	  `EmailAddress` VARCHAR(100) NOT NULL,
	  `IPAddress` VARCHAR(45) NULL,
	  `UserAgentID` INT(11) NULL,
	  `LocationID` INT(11) NULL,
	  `UniqueCode` VARCHAR(20) NULL,
	  `SessionCode` VARCHAR(100) NULL,
	  PRIMARY KEY (`id`),
	  FOREIGN KEY (`StoreID`) REFERENCES stores(`id`)
		ON DELETE SET NULL
		ON UPDATE CASCADE,
	  FOREIGN KEY (`UserAgentID`) REFERENCES user_agents(`id`)
		ON DELETE SET NULL
		ON UPDATE CASCADE,
	  FOREIGN KEY (`LocationID`) REFERENCES locations(`id`)
		ON DELETE SET NULL
		ON UPDATE CASCADE
	) ENGINE=InnoDB;

### locations
_*_ This can be utilized more effectively in the future. As of Dec. 6, 2015, GPS co-ordinates are not recorded.

	CREATE TABLE `locations` (
	  `id` INT(11) NOT NULL AUTO_INCREMENT,
	  `Country` VARCHAR(60) NULL,
	  `Province` VARCHAR(60) NULL,
	  `City` VARCHAR(60) NULL,
	  `PostalCode` VARCHAR(20) NULL,
	  `Longitude` DECIMAL(18,12) NULL,
	  `Latitude` DECIMAL(18,12) NULL,
	  PRIMARY KEY(`id`)
	) ENGINE=InnoDB;

### companies
Payment is done per company.

	CREATE TABLE `companies` (
	  `id` INT(11) NOT NULL AUTO_INCREMENT,
	  `DateCreated` DATETIME NULL,
	  `Name` VARCHAR(200) NOT NULL DEFAULT '',
	  `CategoryID` INT(11) NULL,
	  `FeaturesID` INT(11) NULL,
	  `Active` BIT(1) NOT NULL DEFAULT 0,
	  `Website` VARCHAR(100) NULL,
	  `PhoneNumber` VARCHAR(50),
	  `ExpiryDate` DATETIME NULL,
	  PRIMARY KEY(`id`),
	  FOREIGN KEY (`CategoryID`) REFERENCES company_categories(`id`)
		ON DELETE SET NULL
		ON UPDATE CASCADE,
	  FOREIGN KEY (`FeaturesID`) REFERENCES company_features(`id`)
		ON DELETE SET NULL
		ON UPDATE CASCADE
	) ENGINE=InnoDB;

### company_features

	CREATE TABLE `company_features` (
	  `id` INT(11) NOT NULL AUTO_INCREMENT,
	  `MaxTablets` INT(11) NOT NULL DEFAULT 0,
	  `MaxAccounts` INT(11) NOT NULL DEFAULT 0,
	  `MaxStores` INT(11) NOT NULL DEFAULT 0,
	  PRIMARY KEY(`id`)
	) ENGINE=InnoDB;

### stores
An individual location, connected to a feedback page.

	CREATE TABLE `stores` (
	  `id` INT(11) NOT NULL AUTO_INCREMENT,
	  `DateCreated` DATETIME NULL,
	  `Name` VARCHAR(200) NOT NULL DEFAULT '',
	  `CompanyID` INT(11) NULL,
	  `Active` BIT(1) NOT NULL DEFAULT 0,
	  `URLName` VARCHAR(100) NULL,
	  `Website` VARCHAR(100) NULL,
	  `PhoneNumber` VARCHAR(50) NULL,
	  `LocationID` INT(11) NULL,
	  `FeaturesID` INT(11) NULL,
	  PRIMARY KEY(`id`),
	  FOREIGN KEY (`LocationID`) REFERENCES locations(`id`)
		ON DELETE SET NULL
		ON UPDATE CASCADE,
	  FOREIGN KEY (`CompanyID`) REFERENCES companies(`id`)
		ON DELETE SET NULL
		ON UPDATE CASCADE,
	  FOREIGN KEY (`FeaturesID`) REFERENCES store_features(`id`)
		ON DELETE CASCADE
		ON UPDATE CASCADE
	) ENGINE=InnoDB;

### store_features

	CREATE TABLE store_features (
		`id` INT(11) NOT NULL AUTO_INCREMENT PRIMARY KEY,
		`CollectionTemplate` TEXT NULL,
		`CollectionLocation` TINYINT(2) NULL,
		`SessionCheck` TINYINT(1) NOT NULL DEFAULT 1,
		`WelcomeMessage` TEXT NULL,
		`AllowComments` TINYINT(1) NOT NULL DEFAULT 0,
		`CommentMessage` TEXT NULL
	) ENGINE=InnoDB;

### company_categories
Types of companies, e.g. Restaurant, Hotel, Doctor's Office. A business can only have one category but multiple keywords which describe the business.

	CREATE TABLE `company_categories` (
	  `id` INT(11) NOT NULL AUTO_INCREMENT,
	  `Title` VARCHAR(100) NOT NULL,
	  PRIMARY KEY(`id`)
	) ENGINE=InnoDB;

### company_keywords
List of possible keywords that can be associated with a company, e.g. "Fine Dining", "Indian Cuisine".

	CREATE TABLE `company_keywords` (
	  `id` INT(11) NOT NULL AUTO_INCREMENT,
	  `Title` VARCHAR(100) NOT NULL,
	  `CategoryID` INT(11) NOT NULL,
	  `Aliases` VARCHAR(200) NULL,
	  PRIMARY KEY(`id`),
	  FOREIGN KEY (`CategoryID`) REFERENCES company_categories(`id`)
		ON DELETE CASCADE
		ON UPDATE CASCADE
	) ENGINE=InnoDB;

### company_keywords_link
Links a company keyword with a `company`.

	CREATE TABLE `company_keywords_link` (
	  `id` INT(11) NOT NULL AUTO_INCREMENT,
	  `CompanyKeywordID` INT(11) NOT NULL,
	  `CompanyID` INT(11) NOT NULL,
	  PRIMARY KEY(`id`),
	  FOREIGN KEY (`CompanyKeywordID`) REFERENCES company_keywords(`id`)
		ON DELETE CASCADE
		ON UPDATE CASCADE,
	  FOREIGN KEY (`CompanyID`) REFERENCES companies(`id`)
		ON DELETE CASCADE
		ON UPDATE CASCADE
	) ENGINE=InnoDB;

### accounts
Individual accounts. Each account is connected to one `company` and can have different permissions e.g. manager, owner, CEO, COO, etc...

	CREATE TABLE `accounts` (
	  `id` INT(11) NOT NULL AUTO_INCREMENT,
	  `DateCreated` DATETIME NULL,
	  `FirstName` VARCHAR(100) NULL,
	  `LastName` VARCHAR(100) NULL,
	  `EmailAddress` VARCHAR(100) NULL,
	  `Password` VARCHAR(130) NOT NULL,
	  `CompanyID` INT(11) NULL,
	  `StoreID` INT(11) NULL,
	  `Permissions` TINYINT(3) UNSIGNED NOT NULL DEFAULT 82,
	  PRIMARY KEY(`id`),
	  FOREIGN KEY (`CompanyID`) REFERENCES companies(`id`)
		ON DELETE CASCADE
		ON UPDATE CASCADE,
	  FOREIGN KEY (`StoreID`) REFERENCES stores(`id`)
		ON DELETE SET NULL
		ON UPDATE CASCADE
	) ENGINE=InnoDB;

### transactions
Records all transactions. `value` is stored in cents, preferably CAD. Note that ENUM is _case-sensitive_.

	CREATE TABLE `transactions` (
	  `id` INT(11) NOT NULL AUTO_INCREMENT,
	  `Date` DATETIME NOT NULL,
	  `CompanyID` INT(11) NULL,
	  `Value` INT(11) NOT NULL,
	  `Currency` ENUM('CAD', 'USD') NOT NULL,
	  `Product` VARCHAR(100) NULL,
	  `Confirmed` BIT(1) NOT NULL DEFAULT 0,
	  `PaypalTransactionID` VARCHAR(20) NULL,
	  `PaypalPayerEmail` VARCHAR(100) NULL,
	  `Fraud` VARCHAR(500) NULL,
	  PRIMARY KEY(`id`),
	  FOREIGN KEY (`CompanyID`) REFERENCES companies(`id`)
		ON DELETE SET NULL
		ON UPDATE CASCADE
	) ENGINE=InnoDB;

### promo_codes

	CREATE TABLE `promo_codes` (
	  `id` INT(11) NOT NULL AUTO_INCREMENT,
	  `DateIssued` DATETIME NOT NULL,
	  `IssuerID` INT(11) NULL,
	  `DiscountedValue` INT(11) NOT NULL,
	  `Used` BIT(1) NOT NULL DEFAULT 0,
	  `Code` VARCHAR(50) NOT NULL,
	  `PaypalItemName` VARCHAR(100) NULL,
	  PRIMARY KEY(`id`),
	  FOREIGN KEY (`IssuerID`) REFERENCES accounts(`id`)
		ON DELETE SET NULL
		ON UPDATE CASCADE
	) ENGINE=InnoDB;

### data_cache
`DaysBack` refers to the number of days from `EndDate`. `Domain_AspectID` refers to the Aspect's type id. Default value is treated as a wild card. E.g. if `Domain_StoreID` is `-1` but `Domain_CompanyID` is not `-1`, this would refer to all stores belonging to the specific company. Likewise, if `EndDate` is `0000-00-00 00:00:00.000000`, it refers to the present date (which is constantly changing). `DaysBack` being `-1` refers to the beginning of time to the `EndDate`.

	CREATE TABLE data_cache (
		`DaysBack` INT DEFAULT -1, -- number of days from end date
		`EndDate` DATETIME DEFAULT '0000-00-00 00:00:00.000000',
		`LastModified` DATETIME DEFAULT NULL,
		`Domain_AspectID` INT DEFAULT -1, -- aspect type
		`Domain_StoreID` INT DEFAULT -1,
		`Domain_CompanyID` INT DEFAULT -1,
		`Domain_IndustryID` INT DEFAULT -1,
		`NumberOfClusters` INT DEFAULT 0,
		`TotalAverage` FLOAT(5,2) DEFAULT 0,
		`TotalDataSize` INT DEFAULT 0,
		`CachedData` TEXT DEFAULT NULL,
		PRIMARY KEY (
			`DaysBack`, `EndDate`, `Domain_AspectID`,
			`Domain_StoreID`, `Domain_CompanyID`,
			`Domain_IndustryID`
		)
	) ENGINE=InnoDB;

### support

	CREATE TABLE `support` (
		`id` INT(11) NOT NULL AUTO_INCREMENT,
		`AccountID` INT(11) NULL,
		`Date` DATETIME NOT NULL,
		`Message` TEXT NOT NULL,
		`Resolved` BIT NOT NULL DEFAULT 0,
		PRIMARY KEY(`id`),
		FOREIGN KEY (`AccountID`) REFERENCES accounts(`id`)
			ON DELETE SET NULL
			ON UPDATE CASCADE
	) ENGINE=InnoDB;

### support_responses

	CREATE TABLE `support_responses` (
		`id` INT(11) NOT NULL AUTO_INCREMENT,
		`SupportID` INT(11) NULL,
		`AccountID` INT(11) NULL,
		`Date` DATETIME NOT NULL,
		`Message` TEXT NOT NULL,
		PRIMARY KEY(`id`),
		FOREIGN KEY (`AccountID`) REFERENCES accounts(`id`)
			ON DELETE SET NULL
			ON UPDATE CASCADE,
		FOREIGN KEY (`SupportID`) REFERENCES support(`id`)
			ON DELETE SET NULL
			ON UPDATE CASCADE
	) ENGINE=InnoDB;

### notification_type

	CREATE TABLE `notification_type` (
		`id` INT(11) AUTO_INCREMENT NOT NULL,
		`Title` VARCHAR(100) NULL,
		`Icon` VARCHAR(100) NULL,
		PRIMARY KEY(`id`)
	) ENGINE=InnoDB;

### notifications

	CREATE TABLE `notifications` (
		`id` INT(11) AUTO_INCREMENT NOT NULL,
		`ToAccount` INT(11) NOT NULL,
		`NType` INT(11) NOT NULL,
		`Dismissed` BIT NOT NULL DEFAULT 0,
		`Silent` BIT NOT NULL DEFAULT 0,
		`Title` VARCHAR(255) NOT NULL,
		`Description` TEXT NULL,
		`Date` DATETIME NOT NULL,
		PRIMARY KEY(`id`),
		FOREIGN KEY (`ToAccount`) REFERENCES accounts(`id`)
			ON DELETE CASCADE
			ON UPDATE CASCADE,
		FOREIGN KEY (`NType`) REFERENCES notification_type(`id`)
			ON DELETE CASCADE
			ON UPDATE CASCADE
	) ENGINE=InnoDB;

### milestones

	CREATE TABLE milestones (
		`id` INT(11) NOT NULL AUTO_INCREMENT,
		`StoreID` INT(11) NOT NULL,
		`Title` VARCHAR(100) NOT NULL,
		`FromDate` DATETIME NOT NULL,
		`ToDate` DATETIME NULL,
		PRIMARY KEY(`id`),
		FOREIGN KEY(`StoreID`) REFERENCES stores(`id`)
			ON UPDATE CASCADE
			ON DELETE CASCADE,
		UNIQUE KEY(`StoreID`, `Title`, `FromDate`, `ToDate`)
	) ENGINE=InnoDB;

### milestone_aspects

	CREATE TABLE milestone_aspects (
		`id` INT(11) NOT NULL AUTO_INCREMENT,
		`MilestoneID` INT(11) NOT NULL,
		`AspectID` INT(11) NOT NULL,
		PRIMARY KEY(`id`),
		UNIQUE KEY(`MilestoneID`, `AspectID`),
		FOREIGN KEY(`MilestoneID`) REFERENCES milestones(`id`)
			ON UPDATE CASCADE
			ON DELETE CASCADE,
		FOREIGN KEY(`AspectID`) REFERENCES aspects(`id`)
			ON UPDATE CASCADE
			ON DELETE CASCADE
	) ENGINE=InnoDB;

### session_data
Store additional data associated with a feedback session.

	CREATE TABLE session_data (
		`id` INT(11) NOT NULL AUTO_INCREMENT PRIMARY KEY,
		`SessionCode` VARCHAR(100) NOT NULL UNIQUE KEY,
		`SubmissionTime` INT(11) NOT NULL,
		`Acknowledged` TINYINT(1) NOT NULL DEFAULT 0
	) ENGINE=InnoDB;

### session_data_field
The label is shown to the user while the key is used internally.

	CREATE TABLE session_data_field (
		`SessionDataID` INT(11) NOT NULL,
		`DataLabel` VARCHAR(255) NOT NULL,
		`DataKey` VARCHAR(255) NOT NULL,
		`DataValueLarge` TEXT NULL,
		`DataValueSmall` VARCHAR(255) NULL,
		PRIMARY KEY (`SessionDataID`, `DataKey`)
	) ENGINE=InnoDB;
