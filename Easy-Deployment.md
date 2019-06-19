Various command line parameters passed to the miniONE tool can customize the deployment process, e.g. required OpenNebula version or initial passwords. You can get a list of available switches by running:

```
bash minione --help
```

In most cases, it's not necessary to specify anything and simply proceed with installation.

If needed, the deployment customization is covered by next section "Advanced Installation".

You have to choose between the KVM (default) or LXD evaluation environment. Run the following command under the privileged user **root** to get ready the all-in-one OpenNebula installation with default KVM hypervisor:

```
bash minione
```

Or, for LXD environment:

```
bash minione --lxd
```

Be patient, it should take only a few minutes to get the host prepared. Main deployment steps are logged on the terminal and at the end of a successful deployment, the miniONE tool provides a report with connection parameters and initial credentials. For example:

```
### Report
OpenNebula 5.8 was installed
Sunstone (the webui) is running on:
  http://192.0.2.1/
Use following to login:
  user: oneadmin
  password: t5mk2tvPCG
```

Now, the all-in-one OpenNebula evaluation environment is ready.

The rest of the guide introduces "how to run the very first virtual machine in a single click", "how to control the virtual machine state" and "how to explore the infrastructure defined in the OpenNebula" - first, utilizing the Sunstone web UI, and later using CLI as part of the Advanced sections. If you are familiar with the OpenNebula, you can skip the rest.

**[Next Section »](Validation)**
