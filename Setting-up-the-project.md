# Setting up the project
## 1. First you need to have a SQL Database such as mySQL or MariaDB instaleld on your machine

## 2. Now you need to create an ".env" file in the main root 

## 3. In the env file there are alot of options to configure depending on need but for this project you will only need those:
```
APP_ENV=dev
APP_SECRET= personal app key
MESSENGER_TRANSPORT_DSN=doctrine://default?auto_setup=0
```
```
one of the following database_url
# DATABASE_URL="sqlite:///%kernel.project_dir%/var/data.db"
# DATABASE_URL="mysql://app:!ChangeMe!@127.0.0.1:3306/app?serverVersion=8.0.32&charset=utf8mb4"
# DATABASE_URL="mysql://app:ChangeMe!@127.0.0.1:3306/blog?serverVersion=10.11.2-MariaDB&charset=utf8mb4"
# DATABASE_URL=postgresql://app:ChangeMe!@localhost/blog?serverVersion=16&charset=utf8&defaultTableOptions={"charset":"utf8","collate":"utf8_unicode_ci"}
```

## 4. Now you are ready to start the project, all you need is to type this command after making sure you have php and composer installed on your machine:
```
symfony server:start
```

### Note: you might need to turn on certain features inside of your PHP configurations in php.ini such as extension=pdo_mysql or extension=fileinfo in order to have full access to all features. Just remove the ';' before the configuration word.