### Volumes

The **volume** _Dockerfile_ command maps a docker _host volume_ to the docker _container volume_:

    -v host-volume:/container-volume  

In the command line above, _-v /container-volume_ maps the host volume */host_volume* to the *container volume /container-volume*.
____
**kaptain-menu-debian** exposes the following volumes to connect to external resources:  

<table>
  <thead>
    <tr>
      <th colspan=3>
        Volumes
      </th>
    </tr>
    <tr>
      <th>Container Volume</th>
      <th>External Volume Contents</th>
      <th>Option</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>/menu</td>
      <td>kaptain menu templates and menu scripts to be edited/created.</td>
      <td>required.</td>
    </tr>
    <tr>
      <td>/dest</td>
      <td>the created menu script.</td>  
      <td>optional - if not provided, the created menu script will be stored internally in /dest.</td>
    </tr>
    <tr>
      <td>/userbin</td>
      <td>executable script samples</td>.  
      <td>optional</td>
    </tr>
  </tbody>
</table>
