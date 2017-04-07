All config options have a scope - which define their area of influence.
In ini style config files, this scope is given by the section that the config options are defined.
Plugins are using a fixed scope to retrieve the config options. In the following example, the scope for the **Host** backend with name **H1** is used.

* `[backend]` - defines options in the backend section
* `[backend h1]` - defines options in the backend section for plugins with name "H1"
* `[host h1]` - defines options in the host section for plugins with name "H1"
* `[host h1 workflow:global]` - defines options in the host section for plugins with name "H1" that are used by the workflow named "global"
* `[host h1 workflow:global task:cmssw]` - defines options in the host section for plugins with name "H1" that are used by the workflow named "global" that is using the task named "CMSSW".

The **Host** plugin uses the config section list: ['wms', 'backend', 'local', 'localhost', 'host'] (see also the config description) - this means that options defined in the "wms" section will get overridden by options definied in the "localhost" section.