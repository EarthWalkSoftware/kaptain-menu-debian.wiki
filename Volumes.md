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
        Volumes
      </th>
    </tr>

    <tr>
      <th>Container Volume</th>
      <th>Definition</th>
    </tr>

  </thead>

  <tbody>

    <tr>
      <td>/menu</td>
      <td>
        The /menu volume maps an external directory containing kaptain menu templates and scripts to be acted upon to the internal volume /menu.
        <ul>
         <li>required.</li>
        </ul>
      </td>
    </tr>

    <tr>
      <td>/dest</td>
      <td>
        The /dest volume maps an external directory to store the created menu to the internal volume /dest.  
        <ul>
         <li>required.</li>
        </ul>
      </td>
    </tr>

    <tr>
      <td>/userbin</td>
      <td>
        The /userbin volume maps an external directory to store executable script files to the internal volume /userbin.  
        <ul>
         <li>optional</li>
        </ul>
      </td>
    </tr>

  </tbody>
</table>
