Autoscaling allows for resizing the cluster based on workload demands. This is a guide for setting up auto-scaling on your dataproc cluster, assuming you've installed [Hail on Google Dataproc](https://hail.is/docs/0.2/install/dataproc.html).

We follow these steps from the [Google Cloud documentation](https://cloud.google.com/dataproc/docs/concepts/configuring-clusters/autoscaling), detailed here for Hail:

1. **Enable Auto-scaling API**:
   - Go to the Google Cloud Console and enable the Auto-scaling API for your project.

2. **Create a Dataproc cluster with auto-scaling enabled**:
   - Use the `gcloud` command or the Cloud Console to create a new cluster.
   - Set the `--autoscaling-policy` flag with the desired configuration:
     - `--autoscaling-policy=AUTOSCALING_POLICY_SPEC`
     - `AUTOSCALING_POLICY_SPEC` follows this format: `criteria=EXPRESSION,max=MAXIMUM,min=MINIMUM`
     - `EXPRESSION` defines when to scale (e.g., `cpu-usage=$(hostname)-CLUSTER,50` for 50% CPU usage)
     - `MAXIMUM` and `MINIMUM` set the max and min workers

   Example:
   ```
   gcloud dataproc clusters create CLUSTER \
      --autoscaling-policy 'criteria=cpu-usage=$(hostname)-CLUSTER,50,min=2,max=20'
   ```

3. **Monitor and manage auto-scaling**:
   - Use `gcloud` commands to view auto-scaling policy, pending operations, etc.
   - Example to describe policy: `gcloud dataproc autoscaling-policies describe POLICY_ID`

4. **Update auto-scaling policy** (if needed):
   - Use `gcloud` to update the auto-scaling policy for an existing cluster.
   
   Example:
   ```
   gcloud dataproc autoscaling-policies update POLICY_ID \
      --policy-file=FILE_WITH_NEW_POLICY
   ```

Google's documentation provides more details on defining scaling criteria expressions, setting cooldown periods, managing policies programmatically, and other advanced options.