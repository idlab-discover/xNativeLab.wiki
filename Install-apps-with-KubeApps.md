
First, print your KubeApps authentication token.

```shell
kubectl get --namespace default secret $(kubectl get --namespace default serviceaccount kubeapps-operator -o jsonpath='{range .secrets[*]}{.name}{"\n"}{end}' | grep kubeapps-operator-token) -o jsonpath='{.data.token}' -o go-template='{{.data.token | base64decode}}' && echo
```

This command should print a large string of characters. This is your password to Kubeapps. Secondly, start the port forward to make the Kubeapps service available on your device.

```shell
# Secondly, start the port-forward.
kubectl port-forward -n kubeapps svc/kubeapps 8080:80
```

While this command runs, you can reach the Kubeapps dashboard by surfing to [http://127.0.0.1:8080](http://127.0.0.1:8080). You should see the following login page.

> <img src="https://raw.githubusercontent.com/IBCNServices/TenguLabs/main/images/kubeapps-login.png" width="400" />

Paste the token into the field and press "SUBMIT" to login.

To deploy an app, go to to the Catalog to see all available applications.

> <img src="https://raw.githubusercontent.com/IBCNServices/TenguLabs/main/images/kubeapps-home.png" width="400" />

Choose the application you want to install.

> <img src="https://raw.githubusercontent.com/IBCNServices/TenguLabs/main/images/kubeapps-catalog.png" width="400" />

And press "DEPLOY".

> <img src="https://raw.githubusercontent.com/IBCNServices/TenguLabs/main/images/kubeapps-deploy.png" width="400" />

Fill in a name for the app and press "DEPLOY" again.

> <img src="https://raw.githubusercontent.com/IBCNServices/TenguLabs/main/images/kubeapps-deploy-2.png" width="400" />

While the application is deploying, Kubeapps shows you a description page with useful information about how to use the app.

> <img src="https://raw.githubusercontent.com/IBCNServices/TenguLabs/main/images/kubeapps-installed.png" width="400" />

> Note that most applications by default are only available on the _internal_ network of your cluster. The VPN connects you to the _external_ network of your cluster. Scroll down in the description to see how to set up a port forward to connect to your app from your device.