### Volumes

The **volume** _Dockerfile_ command maps a docker _host volume_ to the docker _container volume_:

    -v /host-volume:/container-volume  

In the command line above, _-v /container-volume_ maps the host volume */host_volume* to the *container volume /container-volume*.
____
**kaptain-menu-debian** exposes the following volumes to connect to external resources:  

<table>
  <thead>
    <tr>
      <th colspan=2>
        Volumes
      </th>
    </tr>
    <tr>
      <th>Container Volume</th>
      <th>External Volume Contents</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>/dest</td>
      <td>The created menu script.
          <ul>
              <li>Optional.</li>
              <li>For example,<br>
                    -v ${HOME}/bin:/dest<br>
                  maps the bin subdirectory of the user's home directory to the /dest internal directory.</li>
          </ul>
      </td>
    </tr>
    <tr>
      <td>/hostdev</td>
      <td>Docker host /dev to docker container /dev.  Used to map the docker host's /dev, instead of the container's.
          <ul>
              <li>Required.</li>
              <li>For example,<br>
                     -v /dev:/hostdev<br>
                  maps the docker host's /dev directory to the /hostdev internal directory.</li>
          </ul>
      </td>
    </tr>
    <tr>
      <td>/menu</td>
      <td>kaptain menu templates and menu scripts to be edited/created.
          <ul>
              <li>Required.</li>
              <li>For example,<br>
                     -v ${HOME}/kaptain/menu:/menu<br>
                  maps the kaptain/menu subdirectory of the user's home directory to the /menu internal directory.</li>
          </ul>
      </td>
    </tr>
    <tr>
      <td>/userbin</td>
      <td>Executable script samples.
          <ul>
              <li>Optional</li>
              <li>For example,<br>
                    -v ${HOME}/bin:/userbin<br>
                  maps the bin subdirectory of the user's home directory to the /userbin internal directory.</li>
              <li>Copies a sample kaptain-menu-debian executable in the ${HOME}/bin directory.</li>
              <li>Creates sample scripts in ${HOME}/bin/kaptain.</li>
          </ul>
      </td>
    </tr>
    <tr>
      <td colspan=2>&nbsp;</td>
      </td>
    </tr>
    <tr>
      <td>/etc/localtime</td>
      <td>Current time-zone information from the docker host.
          <ul>
              <li>Optional</li>
              <li>For example,<br>
                    -v /etc/localtime:/etc/localtime:ro<br>
                  maps the docker host's /etc/localtime subdirectory to the /etc/localtime internal directory;</li>
              <li>Keeps created/edited timestamp synchronized with the docker host's timestamp;
              <li>:ro (read-only) ensures the docker host's localtime cannot be modified from within the container.</li>
          </ul>
      </td>
    </tr>
  </tbody>
</table>
