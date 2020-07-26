# Installation 💻 

Installation of this module and its dependencies is handled by composer. At present, the module is **not** published, and so some additional actions need to be taken when installing the module. 

First, add the following to your composer.json

```json
"require": {
    "ise/web-security-bundle": "dev-main"
},
"repositories": [
    {
        "type": "vcs",
        "url": "https://github.com/GoogleChromeLabs/IseWebSecurityBundle.git"
    }
]
```

Then, run `composer update` to install.

Once the module is successfully installed, in your Symfony project, you'll need to create the appropriate configuration file. To do this, go to `/config/packages/` in your project, and create `ise_web_security.yaml`. This file is where all the configuration for the bundle will live. A basic default configuration pattern will look something like this:

>ise_web_security.yaml

```yaml
ise_web_security:
        defaults:
                coop:
                        active: true
                coep:
                        active: true
                fetch_metadata:
                        active: true
                        allowed_endpoints: ['/test']
        paths:
                '^/path':
                        coop:
                                active: false 
                                policy: 'same-site'
                        coep:
                                active: false
```

Further information on the configuration for the bundle is detailed [here](#).