# What is mongo-express?

mongo-express is a web-based MongoDB admin interface written in Node.js, Express.js, and Bootstrap.

> [github.com/mongo-express/mongo-express](https://github.com/mongo-express/mongo-express)

%%LOGO%%

# How to use this image

```console
$ docker run --network some-network -e ME_CONFIG_MONGODB_URL="mongodb://some-mongo:27017/web_db_1" -p 8081:8081 %%IMAGE%%
```

Then open `http://localhost:8081` or `http://host-ip:8081` in your browser.

## Security Notice

JSON documents are parsed through a javascript virtual machine, so the web interface can be used for executing malicious javascript on a server.

**mongo-express should only be used privately for development purposes.**

# Configuration

The most important environment variables to configure mongo-express are listed below. For more configuration options check environment variable list in the [mongo-express repository](https://github.com/mongo-express/mongo-express?tab=readme-ov-file#usage-docker).

	Name                            | Default                 | Description
	--------------------------------|-------------------------|------------
	ME_CONFIG_MONGODB_URL           | 'mongodb://mongo:27017' | MongoDB connection string. Should include admin username and password if you want to enable admin access to all databases and see server statistics. If admin access is not enabled, it should also include database name ([/defaultauthdb](https://www.mongodb.com/docs/manual/reference/connection-string/#connection-string-components)) to connect to.
	ME_CONFIG_BASICAUTH_ENABLED     | 'true'                  | Enable Basic authentication in mongo-express web UI. Send strings: "true" or "false".
	ME_CONFIG_BASICAUTH_USERNAME    | 'admin'                 | mongo-express web username
	ME_CONFIG_BASICAUTH_PASSWORD    | 'pass'                  | mongo-express web password
	ME_CONFIG_MONGODB_ENABLE_ADMIN  | 'true'                  | Enable admin access to all databases. Send strings: `"true"` or `"false"`
	ME_CONFIG_REQUEST_SIZE          | '50mb'                  | Maximum payload size. CRUD operations above this size will fail in [body-parser](https://www.npmjs.com/package/body-parser).
	ME_CONFIG_SITE_BASEURL          | '/'                     | Set the baseUrl to ease mounting at a subdirectory. Remember to include a leading and trailing slash.
	ME_CONFIG_SITE_COOKIESECRET     | ''                      | String used by [cookie-parser middleware](https://www.npmjs.com/package/cookie-parser) to sign cookies.
	ME_CONFIG_SITE_SESSIONSECRET    | 'secret'                | String used to sign the session ID cookie by [express-session middleware](https://www.npmjs.com/package/express-session).
	ME_CONFIG_SITE_SSL_ENABLED      | 'false'                 | Enable SSL.
	ME_CONFIG_SITE_SSL_CRT_PATH     | ''                      | SSL certificate file.
	ME_CONFIG_SITE_SSL_KEY_PATH     | ''                      | SSL key file.

Keep in mind that some of these variables have their defaults changed from their original values in the Docker image.

In addition, these are the environment variables used only in the entry point of this image:
Name                        | Default | Description
----------------------------|---------|------------
`ME_CONFIG_CONNECT_RETRIES` | `10`    | Number of startup connection retry attempts to be made

## Example

```console
$ docker run -it --rm \
    --network web_default \
    --name mongo-express \
    -p 8081:8081 \
    -e ME_CONFIG_MONGODB_URL="mongodb://mongo:27017/web_db_1" \
    -e ME_CONFIG_BASICAUTH_USERNAME="mongo-express-user" \
    -e ME_CONFIG_BASICAUTH_PASSWORD="fairly-long-password" \
    %%IMAGE%%
```

This example links to a container name typical of `docker compose` and enables basic authentication.
