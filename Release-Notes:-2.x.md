New major release due to an a break in the SCM provider API. Providers are now initialized in a different way.
* [#31](https://github.com/shillner/unleash-maven-plugin/issues/31): The build step that performs the actual release build got a fix that it now can use the configured global and user settings.
* [#32](https://github.com/shillner/unleash-maven-plugin/issues/32): Reworked the parameter resolution for tag name patterns and the base plugin also applies this strategy now for processing step execution context data. It is now possible to use any variable reference in those parameters that is supported by maven. Format is `@{...}` instead of `${...}`.
* [#36](https://github.com/shillner/unleash-maven-plugin/issues/36): Basic support for SSH-based SCM connectors. Public key authentication is supported throug the passphrase parameter. The corresponding SCM provider implementations must implement SSH support. This is the current status:
  * [unleash-scm-provider-svn](https://github.com/shillner/unleash-scm-provider-svn) (2.0.0): There is currently no support for SSH-based connections!
  * [unleash-scm-provider-git](https://github.com/shillner/unleash-scm-provider-git) (2.0.0): Supports SSH-based connections in the following ways
    * On Unix-based systems SSH Agents are supported.
    * On Windows the usage of Pageant is supported.
    * If the passphrase parameter of the Mojo is set, the specified passphrase has precedence over the usage of the agent.


2.1.0
=====
