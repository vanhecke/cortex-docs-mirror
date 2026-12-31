# Configure the memory limitation
> Configure Docker memory limits to manage resources for Cortex engines.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT AGENTIX
src: cortex-xsiam/configure-cortex-xsiam/engines/install-an-engine/docker/docker-hardening-guide/configure-the-memory-limitation, cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/automation/engines/install-an-engine/docker/docker-hardening-guide/configure-the-memory-limitation, cortex-cloud-posture-management/cases-and-issues/investigation-and-response/automation/engines/install-an-engine/docker/docker-hardening-guide/configure-the-memory-limitation, cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/automation/engines/install-an-engine/docker/docker-hardening-guide/configure-the-memory-limitation, cortex-agentix/configure-cortex-agentix/engines/docker/docker-hardening-guide/configure-the-memory-limitation

We recommend limiting available memory for each container to 1 GB.

If **`swap limit capabilities`** is enabled (see **How to check if your system supports swap limit capabilities** above), in Cortex, configure the memory limitation using the following advanced parameters.

[only XSIAM]

1. Edit the engine configuration file either by editing the `d1.conf` file, or if you installed via Shell, you can edit the configuration in the UI as well as editing the file directly. For details, see [Configure engines](../../../configure-engines.md).
2.  Add the following keys.

[/only]

[only XDR CLOUD-PM CLOUD-RT AGENTIX]

1. Edit the engine configuration file either by editing the `d1.conf` file, or If you installed via Shell, you can edit the configuration in the UI as well as editing the file directly. For details, see [Configure engines](../../../../../detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/automation/engines/configure-engines.md).
2.  Add the following keys.

[/only]

[only XSIAM XDR CLOUD-PM CLOUD-RT]

    `"limit.docker.memory": true, "docker.memory.limit": "1g"`

[/only]

[only AGENTIX]

    ```json
    {
      "limit.docker.memory": true,
      "docker.memory.limit": "1g"
    }
    ```

[/only]

    If you do not want to apply Docker memory limitations, you should explicitly set the advanced parameter: `limit.docker.memory` to `false`.
3. Save the changes.
4.  Restart the demisto service on the engine machine.

    `sudo systemctl restart d1`
5. Test the memory limit.
   1. Go to Investigation & Response → Automation → Scripts → New Script.
   2. In the Script Name file, type `TestMemory`.
   3.  Add the following script:

[only XSIAM AGENTIX]

       ```python
       from multiprocessing import Process
       import os


       def big_string(size):
           sys.stdin = os.fdopen(0, "r")
           s = 'a' * 1024
           while len(s) < size:
               s = s * 2
           print('completed creating string of length: {}'.format(len(s)))


       size = 1 * 1024 * 1024 * 1024
       p = Process(target=big_string, args=(size, ))
       p.start()
       p.join()
       if p.exitcode != 0:
           return_error("Return code from sub process indicates failure: {}".format(p.exitcode))
       else:
           print("Success allocating memory of size: {}".format(size))
       ```
   4. In the SCRIPT SETTINGS section, select the script to run on the Single engine and select the engine where you want to run the script.
   5. Save the script.
   6. To test the memory limit, type **`!TestMemory`**. The command returns an error when it fails to allocate 1 GB of memory.

[/only]

[only XDR CLOUD-PM CLOUD-RT]

       ```
       from multiprocessing import Process
       import os


       def big_string(size):
           sys.stdin = os.fdopen(0, "r")
           s = 'a' * 1024
           while len(s) < size:
               s = s * 2
           print('completed creating string of length: {}'.format(len(s)))


       size = 1 * 1024 * 1024 * 1024
       p = Process(target=big_string, args=(size, ))
       p.start()
       p.join()
       if p.exitcode != 0:
           return_error("Return code from sub process indicates failure: {}".format(p.exitcode))
       else:
           print("Success allocating memory of size: {}".format(size))
       ```
   4. In the SCRIPT SETTINGS section, select the script to run on the Single engine and select the engine where you want to run the script.
   5. Save the script.
   6. To test the memory limit, type **`!TestMemory`**. The command returns an error when it fails to allocate 1 GB of memory.

[/only]
