## gist

Boiled-down recipe for what I've managed to do so far.

- install prerequisites
- check out playground and open-data-and-maps
- build map-apps in the latter
- configure and deploy the map-apps
- build and deploy the data TODO

## prerequisites

FIXME fill in
docs/README.md
```
sudo apt-get install build-essential patch ruby-dev zlib1g-dev liblzma-dev git
sudo apt-get install ruby libzip
sudo gem install nokogiri
sudo gem install linkeddata

```

## checkout code:
```
git clone ... open-data-and-maps -b development
git clone ... playground
```

# authorisation

Make sure our SSH config allows us to log in, and we have the
currently hardwired aliases for logging in as joe and admin users.

Assuming your ssh public key has already been added to an account on
sea-0 and sea-map, create a local ~/.ssh/config section as below
(using your own user instead of $USER):

FIXME or use joe?

```
Host sea-0
Hostname sea-0.solidarityeconomy.coop
User $USER

Host sea-map
Hostname sea-map.solidarityeconomy.coop
User $USER

Host sea-0-joe
Hostname sea-0.solidarityeconomy.coop
User $USER

Host sea-map-joe
Hostname sea-map.solidarityeconomy.coop
User $USER

Host sea-0-admin
Hostname sea-0.solidarityeconomy.coop
User admin

Host sea-map-admin
Hostname sea-map.solidarityeconomy.coop
User admin
```

Make sure we can access the right accounts on sea-map and sea-0
(As per map-apps/data/docs/README.md "Authorising keys on the remote server")
(Or roughly equivalently, as per README.md in the playground repo)


FIXME assumes use of joe?
Logged on to sea-0 and sea-map, do:
```
sudo tee -a <~/.ssh/authorized_keys ~joe/.ssh/authorized_keys
sudo tee -a <~/.ssh/authorized_keys ~admin/.ssh/authorized_keys
```

### Build map-app

There should be no `build` directory yet in
`open-data-and-maps/map-app`.  Neither should there be a
`configuration` directory in `open-data-and-maps/map-app/www/map-app`

Choosing the variant `test`, because this is an experiment,

```
cd open-data-and-maps/map-app
make variant=test configure # writes version.json in configuration dir
make variant=test build # packs source into builds/test dir
```

This should create the `build` and `configuration` directories.

### Include and deploy playground



```
cd playground/mini-website
```

FIXME README.md is wrong, should use `make deploy-dry-run`

FIXME Edit `MAP_APP_SRC_DIR := ../../open-data-and-maps/map-app/builds/newbridge/map-app` in Makefile to reference `test` instead?

```
make
make deploy-dry-run
```



### Questions

- why two servers? any functional difference?
- are they used for production/dev?  how can we ensure dev doesn't clobber production?
- should we log in as joe/admin, i.e. use the hardwired ssh aliases implied by the docs?  Or as ourselves?

- Do we need to update the hardwired `MAP_APP_SRC_DIR := ../../open-data-and-maps/map-app/builds/newbridge/map-app` to reference whatever variant we've configured, e.g. `test`?
