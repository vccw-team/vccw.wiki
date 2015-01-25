VCCW includes some customizable variables.

You can customize those variables at `site.yml`.

## Place the configuration file

Place the `site.yml` into the same directory with Vagrantfile.

```
├── LICENSE
├── README.md
├── Vagrantfile
├── provision
└── site.yml
```

Or copy `provision/default.yml` like following command.

```
$ cp provision/default.yml site.yml
```

## Put the variables in the config

Default value is [here](https://github.com/vccw-team/vccw/blob/master/provision/default.yml).

```
hostname: wp.dev
ip: 192.168.33.100
plugins:
  - contact-form-7
  - jetpack
theme: http://example.com/path/to/theme.zip
```

You can put just difference in the `site.yml`.

## Provisioning

Finally just run `vagrant up`.