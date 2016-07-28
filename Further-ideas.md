This page collects some ideas that could be implemented in the future.

- [x] **Dependency management**  
Currently the caller has to manage the creation and linking of the mixins on his own. To improve this, mixinSharp could automatically generate the code that is needed to wire up all mixins (e.g. via constructor injection). The user should be able to configure this behavior (e.g. through an options screen). This management could get complicated, if a class uses two or more mixins and these mixins also include each other. In that case, the wiring should be done by a separate method maybe.
- [x] **include method documentation**  
If a method or property of a mixin has additional documentation (in the form of a documentation comment), this documentation could also be added to the forwarding method.
- [ ] **define access specifier**
Somehow the user could define the access specifier of the forwarding methods, e.g. he could say that some methods should be ```public``` while others should only be ```private``` or even skipped at all. For this, an additional user interaction dialog would be necessary before the generation.
- [ ] **remove obsolete member forwarding**
In case a method is removed from a mixin, it will still be available in the child class and has to be removed manually. This is because mixinSharp currently cannot determine whether the method was created by the user or automatically. By checking the method implementation, it would be possible to identify a forwarding method and remove it if the original method is no longer available in the mixin.
- [x] **add region block around forwarding code**
The generated code that does the method forwarding could be enclosed in a region statement As regions are not everbody's cup of tea, there should be an option to turn this feature on/off.
- [ ] **add option to avoid line breaks in property accessors**
There is already an option to turn additional line breaks in property accessors on/off, but at the moment the option is always set to "Avoid line breaks". The options dialog could be extended to let the user choose between these two settings.
