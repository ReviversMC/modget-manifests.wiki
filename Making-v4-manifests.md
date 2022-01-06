# Making v4 manifests

_Read through everything before starting to make a manifest!_

## Terminology

TODO

## Notes

* This file is a Work In Progress (WIP)!

## Steps

1. Creating the main manifest file
2. Adding the newest versions
3. Adding the mod to the lookup table

### Step One: Creating the main manifest file

Main manifest schema:

```yaml
# yaml-language-server: $schema=../../../../doc/validation-schemas/4.0/main-manifest.json
```

Main manifest template:

```yaml
manifestSpecVersion: 
publisher: 
iconUrls:
  - 
status: 
updatedAlternatives:
  - packageId: 
name: 
description: 
authors:
  - name: 
home: 
source: 
issues: 
support: 
wiki: 
chats:
  discord: 
  irc: 
  others:
    - name: 
      url: 
versions:
  - version: 
```

* `manifestSpecVersion`

As we're making a v4.0 manifest, set this to `"4.0"`.

* `publisher`

Now, this is a little tricky.

If there's an organisation on github, use that as the publisher.
Else, choose the mods appropriate name from the modrinth, curseforge or github page. If it's the same name, pick that one (if they have different capitalisation, choose one without spaces and whatever you think is appropriate (or contact the author and ask them which is correct)).

### Step Two: Adding the newest versions

Version manifest schema:

```yaml
# yaml-language-server: $schema=../../../../../../doc/validation-schemas/4.0/version-manifest.json
```

Version manifest template:

```yaml
- loaders:
    - 
  minecraftVersions:
    - 
  environment:
    server: 
    client: 
  channel: 
  depends:
    - packageId: 
      version: 
  bundles:
    - packageId: 
      version: 
  breaks:
    - packageId: 
      version: 
  conflicts:
    - packageId: 
      version: 
  recommends:
    - packageId: 
      version: 
  thirdPartyIds:
    modrinth: 
    curseforge: 
  license: 
  fileType: 
  md5: 
  downloadPageUrls:
    modrinth: 
    curseforge: 
    sourceControl: 
    others: 
  fileUrls:
    modrinth: 
    curseforge: 
    sourceControl: 
    others:
      - name: 
        url: 
```


__NOTE:__ If two or more versions are for different Minecraft versions, but they have the same version number, then order them from the latest Minecraft version they support to the oldest Minecraft version they support.

__TIP:__ When adding new versions, you can copy the previous version's manifest and just modify what has changed. This way you save time because most fields will be already filled in! ___Be careful to modify what has changed!!___

### Step Three: Adding the mod to the lookup table

Lookup table schema:

```yaml
# yaml-language-server: $schema=./doc/validation-schemas/4.0/lookup-table.json
```

Lookup table entry template:

```yaml
- id: 
  alternativeNames:
    - 
  tags:
    - 
  packages:
    - packageId: 
      loaders:
        - 
```