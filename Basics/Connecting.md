<!--
    vim: tw=0:sw=4:ts=4:expandtab
-->

Getting Connected to Riak
-------------------------

Getting connected to Riak is pretty straightforward. There are three steps to get started and, luckily, you may not need to do all of them.

1. Verify that Riak is listening.
2. Create your configuration file.
3. Connect!

## Verify that Riak is Listening ##

First you need to know Riak's protocol buffers port number.

* If you installed Riak via a package (such as a Debian `.deb` package or Homebrew) or from source and built using `make rel`, then by default the port number on which Riak listens for protocol buffers connections is `8087`. For HTTP connections it will be `8098`.
* If you installed Riak from source and built it using `make devrel` you can assume that there is a 3-node cluster ready and listening on ports `10017`, `10027` and `10037` (`10018`, `10028` and `10038` for HTTP connections).

Fire up a browser and point it to your Riak machine with a URL like `http://127.0.0.1:8098/riak/status`. You can connect to any node in your Riak cluster (you could even have it behind some kind of load balancing proxy). Verify the port number with your admin if you can't get connected. If the port number is right and you can't connect then we need to move on to verifying if Riak is listening. If you get connected at this point, then move on to the next step.

If you can't get connected, the best bet is to make sure Riak is listening on the right IP and port. Open up the `app.config` file and look in the `riak_core` and `riak_kv` sections. Make sure the `http`, `https`, and/or `pb_ip`/`pb_port` configuration values list the IP and port combinations that you're expecting. If you're a developer with a development cluster running on a different machine to the one you intend to connect from using the Riak .NET Client then it is important that IP addresses for `pb_ip`, `http` and `https` (if used) are not set to `127.0.0.1` as this is the loopback address. Binding to this address will prevent any connections from applications not on the local machine from connecting to Riak. If in doubt, the easiest way to solve the IP binding problem is to change all instances of `127.0.0.1` to `0.0.0.0`, which will tell Riak to bind to all interfaces on the machine.

The Riak .NET Client makes use of both the HTTP and PBC interfaces, so it is important that both of these are configured correctly. Where possible, the Riak .NET Client uses the Protocol Buffers API instead of the HTTP API to improve application throughput and performance, but it will fall back to the HTTP API in cases where the required feature set is not available via the Protocol Buffers interface.

When all else fails, [check the wiki][wiki_install].

## Configuring the Riak .NET Client to talk to Riak ##

Now that you can (hopefully) talk to Riak, the next step is to set up the configuration that will let the Riak .NET Client talk to Riak. This can be done manually or automatically depending on your environment.

### Manual Installation and Configuration ###

In your configuration file, create a configuration section for Riak:

```xml
<configSections>
    <section name="riakConfig" type="RiakClient.Config.RiakClusterConfiguration, RiakClient"/>
</configSections>
```

There are features built into [the Riak .NET Client][riak_dotnet_client] to make it very easy to import your Riak settings and create a `RiakClient` instance easily. More on that in a minute...

You've told your application to expect a configuration section, now actually add the configuration section:

```
<riakConfig nodePollTime="5000" defaultRetryWaitTime="200" defaultRetryCount="3">
    <nodes>
        <node name="dev1" hostAddress="riak-test" pbcPort="10017" restPort="10018" poolSize="20" />
        <node name="dev2" hostAddress="riak-test" pbcPort="10027" restPort="10028" poolSize="20" />
        <node name="dev3" hostAddress="riak-test" pbcPort="10037" restPort="10038" poolSize="20" />
    </nodes>
</riakConfig>
```

Here you're creating a 3 node cluster listening on the `riak-test` machine, which is really just a simple cluster like you would create if you walked through the [Riak Fast Track][wiki_ft]. You could just as easily configure a single node, five node, or 60 node cluster. The Riak .NET Client ships with a basic round robin load balancer.

It's important to note that the configuration shown above does not include all possible  configuration options - the remaining options have sane defaults.

| Attribute               | Default       |
| ----------------------- | ------------- |
| `nodePollTime`          | `5000` msec   |
| `defaultRetryWaitTime`  | `200` msec    |
| `defaultRetryCount`     | `3`           |
| `pbcPort`               | `8087`        |
| `restScheme             | `http`        |
| `restPort`              | `8098`        |
| `poolSize`              | `30`          |
| `networkReadTimeout`    | `4000` msec   |
| `networkWriteTimeout`   | `4000` msec   |
| `networkConnectTimeout` | `4000` msec   |

This configuration information can easily be added to a `web.config` or `app.config` file. However, applications don't always have these configuration files so the Riak .NET Client supports the loading of configuration from any configuration file, so long as it takes the same form as the XML listed above.

### On-the-fly Connections ###

As of v1.3.0, the Riak .NET Client supports _on-the-fly_ connections as well as pooling. To enable this feature, set the `poolSize` attribute of a given node to `0`.

## Connecting to Riak ##

At this point, you should have Riak configured to accept connections and the configuration should be set up and ready to go. The next step is to wire up the Riak .NET Client. We made this pretty easy to do using whatever mechanism you'd like. This example shows how you would connect to Riak using plain old .NET. 

```csharp
var cluster = RiakCluster.FromConfig("riakConfig");
var client = cluster.CreateClient();
```

This code assumes that you're using `app.config` or `web.config`. If you're one of those people who isn't using either, but instead have your configuration stored somewhere else, you can use the overload provided that looks like this:

```csharp
var cluster = RiakCluster.FromConfig("riakConfig", @"path\to\riak.config");
var client = cluster.CreateClient();
```

The second parameter specifies the path to the file which takes the configuration. For those of you who are using tools like [FSI][], this overload avoids to need to create hacks or add configuration files elsewhere. All-round win!

After you've connected, you can issue a `Client.Ping()` to make sure you're able to communicate with Riak. `Client.Ping()` returns a [`RiakResult`][riakresult] object. If the `Ping()` is successful `RiakResult.IsSuccess` will be true. At this point, you should get a valid response from Riak. If not, take a look through your configuration, run through the [Riak fast track][wiki_ft], and hit up either the Riak developer mailing list or else the #riak IRC channel on freenode.

## Connecting to Riak via IoC ##

If you don't want to do things the old fashioned way, you can always use an IoC library to get connected to Riak through RiakClient. The [Riak .NET Client sample projects][riak_dotnet_client_samples] demonstrate how to use a variety of IoC containers to wire up RiakClient. Just to take care of your curiosity, here's what this might look like using [Unity][unityplex]:

```csharp
using RiakClient;
using RiakClient.Comms;
using RiakClient.Config;
using Microsoft.Practices.Unity;

namespace Sample.Unity
{
    public static class UnityBootstrapper
    {
        public static IUnityContainer Bootstrap()
        {
            var clusterConfig = RiakClusterConfiguration.LoadFromConfig("riakConfig");

            var container = new UnityContainer();
            container.RegisterInstance<IRiakClusterConfiguration>(clusterConfig);

            container.RegisterType<IRiakConnectionFactory, RiakConnectionFactory>(new ContainerControlledLifetimeManager());
            container.RegisterType<IRiakCluster, RiakCluster>(new ContainerControlledLifetimeManager());

            // tell unity to use the IRiakCluster.CreateClient() function to generate new client instances
            container.RegisterType<IRiakClient>(new InjectionFactory(c => c.Resolve<IRiakCluster>().CreateClient()));

            return container;
        }
    }
}
```

Note: the above sample shows every piece of the puzzle that makes up the wiring of a RiakClient for the purposes of showing you what can be configured. In most cases, all that would be needed is the following:

```csharp
using RiakClient;
using RiakClient.Comms;
using RiakClient.Config;
using Microsoft.Practices.Unity;

namespace Sample.Unity
{
    public static class UnityBootstrapper
    {
        public static IUnityContainer Bootstrap()
        {
            var cluster = RiakCluster.FromConfig("riakConfig");

            var container = new UnityContainer();
            container.RegisterInstance<IRiakCluster>(cluster, new ContainerControlledLifetimeManager());
            container.RegisterType<IRiakClient>(new InjectionFactory(_ => cluster.CreateClient()));

            return container;
        }
    }
}
```

Bootstrapping only needs to happen once in each application and can be called easily like so:

```csharp
var container = UnityBootstrapper.Bootstrap();
```

After which, creating a client is as easy as:

```csharp
var client = container.Resolve<IRiakClient>();
```

You can find more examples of configuring RiakClient in the [`RiakClient.Samples`][riak_dotnet_client_samples] project hosted on Github.

## Summing It Up ##

Connecting to Riak, especially with RiakClient, should be quick and painless. Riak can be configured in many ways, hidden behind reverse proxies, or exposed to the world. We try to handle all of these scenarios through RiakClient.

[riak_dotnet_client]: http://github.com/basho-labs/riak-dotnet-client "Riak .NET Client on GitHub"
[riak_dotnet_client_samples]: http://github.com/DistributedNonsense/CorrugatedIron.Samples "Riak .NET Client sample applications on GitHub"
[wiki_install]: http://docs.basho.com/riak/latest/tutorials/installation/ "Riak installation and setup"
[wiki_ft]: http://docs.basho.com/riak/latest/tutorials/fast-track/ "Riak fast track"
[unityplex]: http://unity.codeplex.com/ "Unity IoC Container"
[riakresult]: https://github.com/basho-labs/riak-dotnet-client/blob/develop/RiakClient/RiakResult.cs "RiakResult object"
[FSI]: http://www.fsharphelp.com/Interactive.aspx "F# interactive"

