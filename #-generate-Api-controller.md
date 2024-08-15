# New Feature: `php artisan lynx:api` Command

## Overview
We are excited to introduce a new feature in our Laravel package that includes a command to streamline the process of creating an `ApiController` along with all its associated files automatically. This command allows you to quickly and efficiently generate an `ApiController` with the `Model`, `Policy`, and `Resource` files.

## How to Use

You can use the new command to create an `ApiController` easily by running the following command in your terminal:

```bash
php artisan lynx:api {name} {--policy=} {--resource=} {--model=} {--module=}


Parameters
{name}: The name of the ApiController you want to create (e.g., Article to create ArticleController).
{--policy=}: The name of the Policy you want to create (optional; e.g., Article, which will create ArticlePolicy).
{--resource=}: The name of the Resource you want to create (optional; e.g., Article, which will create ArticleResource).
{--model=}: The name of the Model you want to associate with the ApiController (optional; e.g., Article).
{--module=}: The name of the module where you want to create the files (optional; e.g., Articles).


Practical Examples
Create an ApiController with all files:


`php artisan lynx:api Article`


This command will generate:

ArticleController
Article Model
ArticlePolicy
ArticleResource
Create an ApiController with custom names:


```
php artisan lynx:api Blog --model=Blog --policy=Blog --resource=Blog
```


This command will generate:

BlogController
Blog Model
BlogPolicy (based on --policy=Blog)
BlogResource (based on --resource=Blog)
Create an ApiController within a specific module:

php artisan lynx:api Article --module=Articles

This command will create the files within the specified module path (Articles).

Notes
If you do not specify any optional flags such as --policy, --resource, or --model, the provided {name} will be used as the default for all files.
Ensure that the module specified with --module exists before running the command.
Frequently Asked Questions (FAQ)
Q: What happens if I do not specify a Model or Policy name?
A: The provided {name} will be used by default for Model, Policy, and Resource.

Q: Can I use this command to create an ApiController in multiple modules?
A: No, you can specify only one module using --module.

