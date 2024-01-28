# Purpose
It has been challenging understanding how to properly access/manipulate actor data.\
This doc acts as a quick primer as well as stating our current recommended patterns.

### tl:dr
- in your `.hbs` template elements, ie. `<input name="system.equipment.offHand" value="{{this.actor.system.equipment.offHand}}">`:
  - `name` attribute is generally required along with the handlebars reference as its `value` or content
- use `template.json` when default values are required
- any changes you make to `template.json` or a config file requires restarting the app/server for them to register and be seen in `this.actor.system`


# The Data
## `template.json`
https://foundryvtt.com/article/system-data-models/
> With the full schema of your DataModel defined, it becomes unnecessary to define the schema using the template.json file. The only fields necessary in that file are to confirm the document types that your system uses, and which fields require additional server-side sanitization as htmlFields

We don't yet have a defined schema as described in the above docs.\
We are instead currently relying on our [`template.json`](https://github.com/AllPurposeName/fabula-ultima-foundry-vtt/blob/main/static/template.json) to do the heavy lifting defining our various actor types and default values.

****IMPORTANT**: Any changes made to `template.json` will require restarting the app/server for them to register and be seen in `this.actor.system`

## The `ActorSheet` classes
There is where it can get pretty confusing.\
Currently there is an empty [`FabulaUltimaActorSheet`](https://github.com/AllPurposeName/fabula-ultima-foundry-vtt/blob/main/src/actor/sheet.js) parent class, which then extends into our:
- [`FabulaUltimaCharacterSheet`](https://github.com/AllPurposeName/fabula-ultima-foundry-vtt/blob/main/src/actor/character/sheet.js)
- [`FabulaUltimaMonsterSheet`](https://github.com/AllPurposeName/fabula-ultima-foundry-vtt/blob/main/src/actor/monster/monster-sheet.js)
- and eventually other sheets like `party`, `stronghold`, etc...

It's in these child sheet classes where your individual listener overrides can be found.\
Some elements, like checkbox inputs, will require a listener to properly display its actual checked status, then `async/await` an `update` to ensure the data is available for the automatic re-render:
```
html.find('.affinity-boxes').on('click', '.affinity-box', async ev => {
   <event manipulation>
   await this.actor.update({
     [`system.affinities.${thisAffinity}.class`]: affinityKeys[nextAffinityIndex],
     [`system.affinities.${thisAffinity}.value`]: AFFINITY_MAP[affinityKeys[nextAffinityIndex]],
   });
})
```
### A note on the `Actor` parent class
The `Actor` class is pretty blackboxy, but we do have the important [`FabulaUltimaActor`](https://github.com/AllPurposeName/fabula-ultima-foundry-vtt/blob/main/src/actor/actor-document.js) subclass extending it that has a hodgepodge of functionality like:
- accessors
- image defaults
- `Actor` constructor access

When I didn't quite understand how `template.json` worked yet, the only way I was able to provide default data at the actor level was via constructor in this file.\
([PR](https://github.com/AllPurposeName/fabula-ultima-foundry-vtt/pull/60/files#diff-4e09096e9d3c5456adf04738a2bd3419aca78bc8c28e1a85fa38caf05362caa4) for reference)\
While this is a viable solution, we want to maintain `template.json` as our source of truth for our defaults.

# Other notes
- Be careful not to reference the exact same editable `this.actor.system` data point in multiple locations as it may unintentionally coerce the data type into an array whose contents correspond to each of those locations.
- It is likely some changes to our data will eventually require migrations to avoid breaking things.\
Reference the [docs](https://foundryvtt.com/article/system-data-models/#:~:text=Migrations,-Migrations) if you run into that situation