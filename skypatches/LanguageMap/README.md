# LanguageMap
Allows mapping firmware languages to different game languages. EU only, as other releases already "map" everything to a specific language (English for NA, Japanese for JP).

The primary usecase is to prevent languages that are "unsupported" by a hack from being used. For example, Void Watcher's HJ8 submission (that got me to finally finish and release this patch) supports English and Spanish, so Spanish is mapped to Spanish, and all other languages are mapped to English, so the only languages the game will use are English and Spanish.

## The technical details
Pretty short patch, but there's some fun stuff to talk about. There's two hooks, one on `GetLanguage`, and one on `GetLanguageType`. In both cases, I let it load the language value from the firmware (the "vanilla value"), and pass that into my custom code to "map" it to the new language.

### Why two functions...?
Yeah, it's weird, and I don't really know what the difference is. `GetLanguageType`'s values are one higher than `GetLanguage`'s (i.e. English is 0 according to `GetLanguage`, but 1 according to `GetLanguageType`). I use the same map for both! For `GetLanguageType`, I just subtract 1 from the vanilla value to make it match `GetLanguage`, and then add it back on before I return. I use r1 for this purpose. I set r1 to 0 for `GetLanguage`'s hook, and 1 for `GetLanguageType`'s hook, and add r1 to the return value at the end.

### patch.py shenanigans
I actually originally wrote this patch months ago (I was probably trying to generalize the "force English" code I wrote for *One More Wish*, I don't remember), and gave up because I *could not* get the parameters working the way I wanted them to. I think part of that was just me not understanding how to use patch parameters in ASM code...? But even when I *did* get it to apply, it just did NOT seem to be acting sane. Turns out this was due to a SkyTemple bug, and my code was (probably) fine! I'm VERY glad [Frostbyte](https://github.com/Frostbyte0x70) figured this one out for her [ForceDebugFlags](https://discord.com/channels/710190644152369162/799584781225820210/1540035031953575976) patch, but the gist is that with patch parameters of type `select`, it would disregard the `type` attribute of an option, so integers would be treated as strings. As such, 0 became "0", and English (language 0x0) became language 0x30, which obviously explodes the game immediately.

Bug explanation aside, my workaround for this was to just manually cast all the parameters back to integers in the `apply` function:
```py
param = self.get_parameters()
# violating convention to get around a skemple bug
for key in param.keys():
    param[key] = int(param[key]) # force all params to be integers
self.__parameters = param
```
The parameters are supposed to be read-only, so I'm violating convention by modifying them and writing them back with `self.__parameters = param`, but hey, no real harm done...?
