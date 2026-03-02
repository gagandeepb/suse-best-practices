Ensure that you are logged in to the Azure account. If you are not logged in, execute the command `az login`.

**Destroy the environment:**

========
. Change the directory to the terraform azure provider path:
+
```quotes
$ cd /home/*<{projUser}>*/ha-sap-terraform-deployments/azure
```

1. List the terraform workspaces:

   ```quotes
   $ terraform workspace list
     default
   * <WORKSPACE NAME>
   ```
2. Choose the terraform workspace that has been used to create this project:

   ```quotes
   $ terraform workspace select *<WORKSPACE NAME>*
   ```
3. Destroy the terraform workspace that has been used to create this project:

   ```quotes
   $ terraform destroy
   ```
   ========
