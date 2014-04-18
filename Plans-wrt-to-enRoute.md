I would like to propose to use my enRoute work as the theme for the hackaton (like baselining was last year). There are a number of issues I would like to have solved.

* Plugins & Templates should become fully repository based
* We should have a built-in Plugin repository which is provided by bndlib. For plugins, we should adopt the OSGi model of PID:[key=value]... and preferably use the DS API/Annotations? It is currently a big mess, grown way beyond what it was supposed to do.
* Repositories should *not* hold any JARs. Github slows down commits with binaries and in general it is inefficient. All repos should hold a URL for their source and eagerly fetch their content. 
* The content/scope of the repository must be under source control
* A central cache for the binaries that is forbidden to hold state. I.e. the presence or absence of an artifact must not indicate membership.
* Editing the repository's scope can be done via editing a standardized text file or dragging/dropping URLs. These can be (non-file) urls to the resource or they can be specialized URLs that represents collections or specific artifacts.
* A service interface needs to be made to search a remote repository. This search should be requirement based, free text, per sha(s), and provide update information. This service interface must also support handling the specialized URLs that are dropped on the repository.
* We need to integrate bindex inside bnd. The Require/Provide Capability model has become such an intrinsic part of our model that the separation is hurting us. I looked at it (and already copied) the base classes in bndlib for indexing. I think this is very little work to port because bindex was based on similar classes as in bnd (it originally had the same source) except for one part (which stopped me). The current bindex has a built in heuristics database that provides Requirements and Provisions for resources that do not have any encoded (e.g. older extenders that do not provide an extender capability. Bindex can also accept an external file as well that I think we need to discuss. These heuristics are necessary but we need to see if this the right way. Or we make this db easier to share (via repos) or we provide fragments for these old/incompatible bundles.
* We need to clean up our offline build system act. See later.

Fortunately, I think I have all the parts working (like Baselining last year), it just needs integration with bnd(tools) and I need other people to start using it to get the right feedback.

### Offline build
I wanted to setup gradle for the enRoute template so I had to dive into it again. And though it works well now thanks to Ferry's stubborn efforts despite us ignoring him. However, unfortunately I disagree with the philosophy, intentions, and some of its execution so we need to discuss this.

1) bnd is about the engine that built. This means that any function we offer should be represented in bnd and **not** in the offline build tool. I.e. the purpose of the build tool is to provide the user the capability to 

5.5 adasd


