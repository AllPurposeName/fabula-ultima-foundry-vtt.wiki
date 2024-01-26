# Purpose
It has been challenging understanding how to properly access/manipulate actor data.\
This doc acts as a quick primer as well as stating our current recommended patterns.

### tl:dr
- in your `.hbs` template elements, ie. `<input name="system.equipment.offHand" value="{{this.actor.system.equipment.offHand}}">`:
  - `name` attribute is generally required along with the handlebars reference as its `value` or content
- use `template.json` when default values are required
- any changes you make to `template.json` or a config file requires restarting the app/server for them to register and be seen in `this.actor`


# The Data

## `template.json`
https://foundryvtt.com/article/system-data-models/
We don't yet have a defined schema as described in the above docs.\
We are instead relying on our [`template.json`](https://github.com/AllPurposeName/fabula-ultima-foundry-vtt/blob/main/static/template.json) to do the heavy lifting describing our various actor types and default values.

## The `ActorSheet` classes
There is where it can get pretty confusing.\
Currently there is an empty [`FabulaUltimaActorSheet`](https://github.com/AllPurposeName/fabula-ultima-foundry-vtt/blob/main/src/actor/sheet.js) parent class, which then extends into our:
- [`FabulaUltimaCharacterSheet`](https://github.com/AllPurposeName/fabula-ultima-foundry-vtt/blob/main/src/actor/character/sheet.js)
- [`FabulaUltimaMonsterSheet`](https://github.com/AllPurposeName/fabula-ultima-foundry-vtt/blob/main/src/actor/monster/monster-sheet.js)
- and eventually other sheets like `party`, `stronghold`, etc...

It's in these child sheet classes where your individual lister overrides can be found.\
Some elements, like checkbox inputs, will require a listener to properly display its actual checked status, then `async/await` an `update` to ensure the data is available for the automatic render:
```
html.find('.affinity-boxes').on('click', '.affinity-box', async ev => {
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

# TODO
- multiple references to same editable data points can result in bad behavior
- migrations