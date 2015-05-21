Pyblish RPC is the successor to Pyblish Endpoint.

<br>
<br>
<br>

### Motivation

The reasoning below can be summarized by:

- API on API
- Resources versus function calls

##### API on API

Pyblish Endpoint is a RESTful API to Pyblish. It encapsulates the functionality into standard RESTful "resources" that are then accessed via standard GET, PUT and POST requests. The fruits of it's success can be seen in the current (0.2.8) version of Pyblish QML.

The problem however is maintenance.

The benefit of Pyblish Endpoint lies in it's separation between private and public API; any change to Pyblish can be countered to maintain backwards compatibility through Endpoint. The problem is, Pyblish already provides a backwards compatible API.

It has become clear to me, whilst studying and working with RESTful that it is very good at keeping a public interface consistent. At binding together disparate parts into a unified whole. In the case of Pyblish, there is only one part and it is as already consistent. This means twice the amount of work to develop and maintain for no real benefit.

What we have built is a versioned, well-defined API on-top of another versioned, well-defined API.

#### Resources

RESTful is all about resources. About identifying what constitutes a resources in your API and exposing non-verbs to interact with it; such as POSTing to `/session` with your credentials. That may mean to login.

In case of Pyblish, the primary call is to process a plug-in, but "process" is a verb and thus isn't a good fit for RESTful. Instead, Pyblish Endpoint is built around `/state`. Posting to state means to process, because you are effectively requesting a change or addition to the current state. Modifying state, such as altering the data members of an Instance or Context is done via PUT, and querying via GET.

It works and showcases the underlying beauty and simplicity of a RESTful development style and once I got the hand of resources vs. verbs most problems went out the door. But, this is also where a need for an additional, completely different API became necessary and thus an additional maintenance cost.

Diving back into the API provided by Endpoint required a shift in thinking and re-learning things that may have been forgotten whilst working with the core API, which is primarily verb-based and not resource based.

It became clear that though resources and RESTful is intuitive and extensible, a completely separate API was too much of a burden to maintain and keep up to date with the core API.

<br>
<br>
<br>

### The Solution

RPC creates a direct link between client and server. It means we are able to fully mirror the existing Pyblish API and provide clients with an identical experience - interface-wise. There is of course the remaining issue supported data types, which means primarily JSON-compatible data is able to cross over.

- Pyblish Endpoint: ~360 requests/sec.
- Pyblish RPC: ~1600 requests/sec

As RPC allows for an identical interface, we might be able to employ identical logical operations via dependency injection.

For example, the current logical loop looks something like this.

```python
def publish():
  for plugin in pyblish.api.discover():
    for instance, error in plugin().process(context):
      pass
```

Which means that it has to be re-implemented in Endpoint, as it cannot access `pyblish.api.discover`, nor does it have access to plug-ins directly enough to call methods on them.

With a mirrored RPC API, we can transform the above function using DI.

```python
def publish(discover, process):
  for plugin in discover():
    for instance, error in process(plugin, context):
      pass
```

In this case, the discovery and processing mechanisms are *injected* into the function at run-time, which means we can inject original function from `pyblish.api`, or alternative ones from an RPC API.

```python
import pyblish_rpc
import pyblish.api

pyblish.api.publish(pyblish_rpc.discover, pyblish_rpc.process)
```