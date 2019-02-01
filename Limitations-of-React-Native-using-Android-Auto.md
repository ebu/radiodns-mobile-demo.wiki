React Native is overall a great framework that solved many problems like how to build rapidly a beautiful UI in a short span of time that is also performant. But there is a severe limitation due to the fact of having our main logic being only run inside a JavaScript interpreted bundle that runs only when the main activity of our application is running.

The strength of this pattern is having the state of the app in one central place. And by having redux we ensure that the state is propagated properly to every view and native modules via reactive components.

But when trying to integrate Android Auto well this is where it goes bad. See Android Auto builds our app's interface from metadata retrieved from a native service (MediaBrowserService). So Android Auto expects that this service will fetch and return to it its data and provide bindings to the native modules to actually play the stream. And the issue is that we need the JS bundle to be running in order to update our central state but the JS bundle is started only when the user starts the main activity and Android Auto doesn't require this activity in order to work! It only need our MediaBrowserService.

As a solution, one could think of allowing the service to have an internal state and managing the playback itself without the help of the JS bundle BUT we would have two sources of truth and we would have to synchronize them (With all the problems that would ensue). So this is anti-pattern as we explicitly wanted to have only ONE source of truth in our app.

So this is where React Native capabilities reach their limit.