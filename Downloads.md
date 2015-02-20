<!--
    vim: tw=0:sw=4:ts=4:expandtab
-->

Current Version
---------------

The Riak .NET Client is still in very active development. The authors are constantly updating the library in an effort to keep up to speed with the changes made in Riak as well as keeping our users happy. If you're keen to get your hands on it you have the following options:

* Grab the source directly from our GitHub repository. ([development][] | [stable][])
* Install the Riak .NET Client [NuGet package][nuget] directly into your project via Nuget.
* Download a release from GitHub. ([releases][])

If you're a user of Visual Studio the easiest option is to install the Nuget package. This can be done via the Nuget Package Management GUI, or from the Package Manager Console:

```powershell
PM> Install-Package RiakClient
```

Sample Applications
-------------------

If you're anything like us, you'll appreciate a few sample applications to base your code off even if the [documentation][wiki] is really good. For that reason we've provided a few sample applications to get you started.

The sample applications can be found in our [samples repository][samples]. The samples include:

* A [Session State Provider][session_state] provider which uses the Riak .NET Client to store ASP.NET session state in Riak.
* A .NET client for [Sean Cribbs][]' chat application, [YakRiak][].
* A generic sample application which shows many of this library's features and demonstrates how to configure and wire-up the Riak .NET Client using:
    * [Autofac][]
    * [Ninject][]
    * [StructureMap][]
    * [TinyIoC][]
    * [Unity][]

[Autofac]: http://code.google.com/p/autofac/ "Autofac IoC"
[Ninject]: http://ninject.org/ "Ninject IoC"
[Sean Cribbs]: http://twitter.com/seancribbs "Sean Cribbs @ Twitter"
[StructureMap]: http://structuremap.net/structuremap/ "StructureMap IoC"
[TinyIoC]: https://github.com/grumpydev/TinyIoC "TinyIoC"
[Unity]: http://unity.codeplex.com/ "Unity IoC"
[YakRiak]: https://github.com/seancribbs/yakriak "YakRiak - a Riak-based Chat application"
[development]: https://github.com/basho-labs/riak-dotnet-client/tree/develop/ "Development branch"
[stable]: https://github.com/basho-labs/riak-dotnet-client/tree/master/ "Master (stable) branch"
[wiki]: https://github.com/basho-labs/riak-dotnet-client/wiki/
[nuget]: https://www.nuget.org/packages/RiakClient/ "NuGet Package"
[releases]: https://github.com/basho-labs/riak-dotnet-client/releases/ "Releases on GitHub"
[samples]: https://github.com/DistributedNonsense/CorrugatedIron.Samples/ "Samples"
[session_state]: http://msdn.microsoft.com/en-us/library/aa478952.aspx "Session State Providers"

