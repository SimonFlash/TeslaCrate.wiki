TeslaCrate - Developed by Simon_Flash (mcsimonflash@gmail.com)  
Current Version: 1.0.0  
Status: Active -> New features and updates are in development  

***

## Overview

The TeslaCrate configuration file is divided into 4 primary sections - config, crates, rewards, and storage. It is strongly recommend to never update storage manually, especially while the server is running.

The teslacrate.conf file is HOCON formatted (an extension of JSON), so it is important to ensure spacing, braces, quotes, and everything else in the file is configured properly. If a parsing error exists, you will receive an error similar to
```
[com.mcsimonflash.sponge.teslacrate.managers.Config:loadConfig:39]: java.io.IOException: configurate.typesafe.config.ConfigException$Parse: Reader: 42: Expecting close brace } or a comma, got end of file
```

## Config

The config section contains the overall configuration options for TeslaCrate. As nearly all features are customizable by crate, this section is quite short.

***

#### strict-chance-sum=boolean (true/false)
If set to true, a crate with a `chance-sum` metadata value that is different than the actual value will fail to load. If false, only a warning will be shown.

***

## Crates

The crates section is the location for all TeslaCrate crates. Each crate is represented by it's name, which is a unique identifier for that crate used in all commands, error message, and key identities. The following sub-nodes exist for each crate.

#### display="String" (Crate)
The name of the crate in text representatives. When a crate needs to be uniquely identified, the crate name will be shown instead.

***

### Crates -> Keydata

The keydata sub-section contains specifics regarding the key for a crate. 

#### display="String" (Key)
The name of the key in text representatives. This is generally only used for physical keys.

***

### Crates -> Keydata -> Physical

The physical section contains specifics regarding physical keys. Declaring this node in the keydata section identifies this crate as having a physical key.

#### id="String" (Key)
The id of the item used as a key. This should be in the form `<modid>:<itemid>`, such as `minecraft:slime`.

***

### Crates -> Metadata

The metadata sub-section contains variations that modify the behavior of the crate.

#### chance-sum=double
The value that all reward chances should add up to. If declared and the sum of all chances is different, a warning will be given or the crate will fail to load based on `config:strict-chance-sum`. To simulate percents, set this value equal to 100.

#### msg-announce="String"
The format used for broadcasting receiving rewards. Use `<crate>` for the display of the crate, `<player>` for the name of the player, and `<reward>` for the display of the reward. If set to `""`, no announcement will be shown. Rewards that do not have displays will not be announced.

#### msg-player="String"
The format used for messaging players receiving rewards. The same placeholders and rules of `msg-announce` apply.

***

### Crates -> Rewards

The rewards sub-section (for crates) defines all rewards this crate contains and their chance.

#### \<reward-name\>=double
Defines the chance of the reward `reward-name` being obtained from this crate. At least 1 reward must be specified.

***

## Rewards

The rewards section holds the rewards crates may use. Unlike many other plugins, all rewards may be used globally across multiple crates. Each reward is categorized into a type and is then represented by it's name, which is a unique identifier for that reward used to define it in crates or compound rewards.

***

### Rewards -> General

All rewards contain these nodes regardless of their type.

#### display="String" (Reward)
The name of the reward in text representatives. Used in broadcasts and/or messages.

***

### Rewards -> Command

The sub-section for command type rewards, which define a single command to be executed. Note that commands are not checked for validity before being run - always test your crates before putting them on a production server!

#### command="String"
The command to be executed by the server, without a preceding `/`.

***

### Rewards -> Compound
The sub-section for compound type rewards, which define multiple rewards to be executed. The behavior of including a compound reward in the reward list is not defined.

#### rewards=[List\<reward-name\>]
The list of simple rewards included in the compound reward. The list is a series of reward-names as Strings that are comma-separated.

***

### Rewards -> Item
The sub-section for item type rewards, which defines an item to be given to the recipient.

#### id="String" (Item)
The id of the item for the reward. This should be in the form `<modid>:<itemid>`, such as `minecraft:slime`.

#### quantity=int
The quantity of the item given.

***

## Storage
Internal storage for keys and locations. This will be migrated to a separate file in the future.

### Storage -> Keys
Contains the UUID of a player and the number of virtual keys they have.

### Storage -> Locations
Contains the location of a crate and the crate name.

***

## Default Config
```
# TeslaCrate - Developed by Simon_Flash
#
# For reference, check out the TeslaCrate Wiki
# Which unfortunately doesn't exist. Sorry.
#
# For support, check out my Discord server
# https://discordapp.com/invite/4wayq37
#
# Note: This is a work in progress!
# Please keep an eye out for updates
# Contact me if you experience bugs
# And send me some new suggestions!

config {
    strict-chance-sum=false
}
crates {
    basic {
        display="Basic"
        keydata {
            display="Basic Crate Key"
        }
        metadata {
            chance-sum=100
            msg-announce="&b<player> &fhas won &b<reward> &ffrom a &b<crate> &fcrate!"
            msg-player="&fYou won a <reward> &ffrom a &b<crate> &fcrate!"
        }
        rewards {
            example-command=60
            example-compound=10
            example-item=30
        }
    }
    physical {
        display="Physical"
        keydata {
            display="Physical Key"
            physical {
                id="minecraft:tripwire_hook"
            }
        }
        metadata {
            msg-announce="&b<player> &fhas won &b<reward> &ffrom a &b<crate> &fcrate!"
            msg-player="&fYou won a <reward> &ffrom a &b<crate> &fcrate!"
        }
        rewards {
            example-item=1
        }
    }
}
rewards {
    command {
        example-command {
            command="broadcast Hey, <player>!"
            display="Shoutout"
        }
    }
    compound {
        example-compound {
            display="Diamond and Shoutout"
            rewards=[
                "example-command",
                "example-item"
            ]
        }
    }
    item {
        example-item {
            display="Diamond"
            id="minecraft:diamond"
            quantity=1
        }
    }
}
storage {
    keys {}
    locations {}
}
```