# Prerequisites

Please make sure the following items are available on the system you are trying to build the Germinate Builder on.

- [**Germinate**](https://github.com/germinateplatform/germinate) source code
- [**Gatekeeper**](https://github.com/germinateplatform/germinate-gatekeeper) source code
- [**Apache Tomcat**](http://tomcat.apache.org/) (8.0.47 or above)
- [**Java JDK**](https://www.java.com/) (8 or above)
- [**MySQL**](https://www.mysql.com/) (5.6.1 or above)

# Setup

## Database
The Germinate Builder uses a very simple database to keep track of the instances that can be built using the web interface. To set this database up, run the `database/germinate_builder.sql` file against an empty MySQL database.

For the Germinate Builder to be able to talk to this database, set up a database user that has read permissions on all tables. The database and user information will be required in the `config.properties` file that is explained in the section below.

## Configuration

### Database
Here is a description of the columns of each table within the database:

#### `instance_types`
_This table should not be touched._
<dl>
<dt><code>id</code></dt><dd>The primary key of the table.</dd>
<dt><code>description</code></dt><dd>The description of the instance type.</dd>
</dl>

#### `instances`

The `instances` table contains the Germinate and Gatekeeper instances that can be deployed using the web interface.

<dl>
<dt><code>id</code></dt><dd>The primary key of the table.</dd>
<dt><code>deploy_name</code></dt><dd>The name of the webapp that is deployed to Tomcat. If you want your Germinate/Gatekeeper to appear as <code>http://domain/this-is-a-test</code>, then this column should contain <code>this-is-a-test</code></dd>
<dt><code>instance_name</code></dt><dd>For Germinate instances, this represents the name of the subfolder within the <code>instance-stuff</code> folder in the source code.</dd>
<dt><code>display_name</code></dt><dd>The name that is displayed on the Germinate Builder web interface when selecting the instances to build.</dd>
<dt><code>url</code></dt><dd>The URL of the deployed product.</dd>
<dt><code>url_description</code></dt><dd>The name to display to represent this URL.</dd>
<dt><code>browser_opt</code></dt><dd>Set to <code>false</code> for production environments, set to one of <code>safari, gecko1_8, ie8, ie9, ie10</code> for browser-specific optimization. This significantly reduces compile time, but should never be used for production</dd>
<dt><code>compile_opt</code></dt><dd>Set to <code>0</code> for production environments, set to <code>1</code> for faster compile time for testing.</dd>
<dt><code>google_analytics</code></dt><dd>Should Google Analytics be enabled? This is useful to be able to disable Google Analytics on a test build, so that the statistics aren't biased.</dd>
<dt><code>tomcat_url</code></dt><dd>The deployment URL of Tomcat. This usually ends with <code>/manager/text</code></dd>
<dt><code>tomcat_username</code></dt><dd>The username of a Tomcat user that has at least the `manager-script` role.</dd>
<dt><code>tomcat_password</code></dt><dd>The password for the Tomcat user.</dd>
<dt><code>enabled</code></dt><dd>Should this instance be enabled in Germinate Builder. Set to <code>0</code> to hide instances from the user interface.</dd>
<dt><code>type_id</code></dt><dd>Foreign key referring to the <code>instance_types</code> table. This differentiates between instances of Germinate and Gatekeeper.</dd>
</dl>

#### `user_permissions`
Germinate Builder can either be used with or without user authentication. Using it without user authentication means that anyone who is able to see the web interface can initiate a build process. This may be useful if you are running the Germinate Builder on an internal server or behind Apache password protection.

If you want to use the integrated user authentication, you will need a working copy of Germinate Gatekeeper running on your server. You can then grant access permissions to Gatekeeper users and they can log in with their Gatekeeper credentials. This is particularly useful if you are already using Gatekeeper and just want to grand access permissions to existing users.

The `user_permissions` table is used to say which user has access to which instance within the Germinate Builder.

<dl>
<dt><code>id</code></dt><dd>The primary key of the table.</dd>
<dt><code>user_id</code></dt><dd>The id of the user within the Gatekeeper <code>users</code> table.</dd>
<dt><code>id</code></dt><dd>Foreign key referring to the item in the <code>instances</code> table.</dd>
</dl>

### `config.properties`

```ini
path.germinate=<Path to the Germinate source code>
path.gatekeeper=<Path to the Gatekeeper source code>
path.ant=<Path to the Ant executable>

api.key=<API key of Crowdin, required if you want to download translations>

build.enabled=<Should the option to deploy to Tomcat be enabled?>
s3.upload.enabled=<Should the option to upload to Amazon AWS be enabled?>

email.address=<The email address used to send notification emails>
email.username=<The username for this email address>
email.password=<The password for this email address>
email.server=<The email server for this email address>
email.port=<The port for the email server>

builder.server=<The database server hosting the Germinate Builder database>
builder.database=<The name of the actual database within the server>
builder.username=<The username for the user with access to the database>
builder.password=<The password for the user with access to the database>

gatekeeper.server=<The database server hosting the Germinate Gatekeeper database>
gatekeeper.database=<The name of the actual database within the server>
gatekeeper.username=<The username for the user with access to the database>
gatekeeper.password=<The password for the user with access to the database>

amazon.s3.access.key=<The Amazon AWS access key>
amazon.s3.access.key.secret=<The Amazon AWS access key secret>
amazon.s3.bucket.name=<The name of the Amazon AWS bucket>
amazon.s3.target.folder=<The target folder within the bucket. Use "%s" to make room for a date placeholder>
```

### `build.properties`

```ini
project.name=<The deployment name of the web application, e.g. "germinate-builder"
tomcat.manager.url=<The deployment URL of Tomcat. This usually ends with "/manager/text">
tomcat.manager.username=The username of a Tomcat user that has at least the `manager-script` role.</dd>
tomcat.manager.password=The password for the Tomcat user.

```

## Deployment
Once the database and configuration are taken care of, deploying the Germinate Builder is a matter of running `ant` in the root directory of the source code. This will then build and deploy the Builder.

Once this finishes, you will be able to use the web interface. Depending on the configuration this will require you to log in using a Gatekeeper user account.