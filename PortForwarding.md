## A Note on Port Forwarding
This is the command to forward the port of a given pod

```
kubectl --namespace civic-dashboard port-forward pod/my-app-pod-abc123 <pod-port>:<localhost-port>
```

Substitute:
- `my-app-pod-abc123` for your actual pod name by running `kubectl get pods`
- `pod-port` with the pod's port (controlled from the `values.yaml` file of the helm chart)
- `localhost-port` Choose any port you wish but be mindful that you can only forward one pod to one port, so make sure all target ports on localhost are unique.

Finally, validate the port  was successfully forwarded, run the following command:

```
curl https://localhost:<localhost-port>
```

If the return code is 200 or some health check message, then congratulations! You now have the means to view all of the available tools.