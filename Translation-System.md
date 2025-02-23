# Translation System
New Light offers channel translation in order to allow for members of multiple nationalities and backgrounds. 

### Command List
* `translate <language> <text>`; Translate text to a target language (Use the TWO (2) Letter Language Code)
* `configTranslate [ct, configT] <option> <channel> <language> <onBool>`; as
  * Option: `add`, `remove`, `modify`, or `list`; Adds a new channel, removes a current channel, or lists all current channels.
  * Channel: Channel ID or Mention/Link; The channel to translate to & from.
  * Language: The TWO (2) Letter code for the target language; This is what language the channel is dedicated to. Ex. spanish-chat's language would be `es` for Spanish.
  * onBool: `true` or `false`; If translation to/from this channel is enabled.

#### Modifying Channels
To modify a channel, use `n!configTranslate modify CHANNEL` as the base. Any parameter you *DO NOT* want modified, type `none` for that parameter.