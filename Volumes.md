### Volumes

The **volume** _Dockerfile_ command maps a docker _host volume_ to the docker _container volume_:

    -v host-volume:/container-volume  

In the command line above, _-v /container-volume_ maps the host volume */host_volume* to the *container volume /container-volume*.
____
**kaptain-menu-debian** exposes the following volumes to connect to external resources:  

<table>
  <thead>
    <tr>
      <th colspan=2>
        Framework Environment Variables
      </th>
    </tr>
    <tr>
      <th>Variable Name</th>
      <th>Usage</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>KPT_ARGS</td>
      <td>
        An array containing the command-line to pass to the kaptain application.
        <ul>
         <li>read-only</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>KPT_ARGS</td>
      <td>
        An array containing the command-line to pass to the kaptain application.
        <ul>
         <li>read-only</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>
