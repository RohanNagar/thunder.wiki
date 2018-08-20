### Quick start guide

If you don't want to create your own CA for testing you can always use the default one already in the thunder config directory. The default java key store is called "dev-server.jks" and is already defined in the dev config file. The only action you need to take it to import the ca-chain.cert.pem file also located in the config folder.
Once imported you need to trust the certificate and you you'll be ready to test your HTTPS functionality!