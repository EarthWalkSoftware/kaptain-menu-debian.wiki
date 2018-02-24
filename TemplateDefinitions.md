### Template Definitions

## Framework Variables and Definitions  

### Global Framework Environment Variables  

The following environment variables are defined in the _kaptain-menu_ script and have the following meanings. 
 Many may be modified (as indicated) either in the _kaptain-menu_ script, or in the **docker run** command.  

<table>
  <thead>
    <tr>
      <th colspan=2>
        Global Framework Environment Variables
      </th>
    </tr>
    <tr>
      <th>Variable Name</th>
      <th>Usage</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>kaptain_cmd</td>
      <td>
        The result returned from Kaptain after building the command line.  
        <ul>
            <li>Read-only</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>kaptain_grammar</td>
      <td>
        The template file loaded into memory.  
        <ul>
            <li>Read-only</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>KPT_DEST</td>
      <td>
        The (internal) path to the menu file in the specified /menu volume.  
        <ul>
            <li>Read-only</li>
            <li>Value is "/menu/${KPT_MENU}".
        </ul>
      </td>
    </tr>
    <tr>
      <td>KPT_FILE</td>
      <td>
        The (internal) path to the menu file in the specified /menu volume.  
        <ul>
            <li>Read-only</li>
            <li>Value is "/menu/${KPT_MENU}".
        </ul>
      </td>
    </tr>
    <tr>
      <td>KPT_GRAM</td>
      <td>
        The (internal) path to the generated menu grammar file in the specified /dest volume.  
        <ul>
            <li>Read-only</li>
            <li>Value is "/dest/${KPT_MENU}.grm".
        </ul>
      </td>
    </tr>
    <tr>
      <td>KPT_RUNF</td>
      <td>
        The (internal) path to the generated command-line script file in the specified /userbin volume.  
        <ul>
            <li>Read-only</li>
            <li>Value is "/userbin/run-${KPT_MENU}".
        </ul>
      </td>
    </tr>
  </tbody>
</table>  

____  
### Template Framework Environment Variables  

The following environment variables are defined in the _kaptain-menu_ script and have the following meanings. 
 Many may be modified (as indicated) either in the _kaptain-menu_ script, or in the **docker run** command.  

<table>
  <thead>
    <tr>
      <th colspan=2>
        Template Framework Environment Variables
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
        An array containing the command-line arguments to the kaptain application.
        <ul>
             <li>Read-only</li>
             <li>Initializes the setting of the 'Run-time Arguments' template field;
             <li>Defaults to empty.
        </ul>
      </td>
    </tr>
    <tr>
      <td>XAUTH</td>
      <td>
        The x-socket docker auth.  
        <ul>
             <li>Read-only</li>
             <li>Defaults to '/tmp/.docker.xauth'</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>XSOCK</td>
      <td>
        The x-socket definition for the command application target x11 server-client interface.  
        <ul>
             <li>Read-only</li>
             <li>Defaults to '/tmp/.X11-unix'</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>  

____  
### Template Framework Volume Definitions  
The following volumes are defined in the _kaptain-menu_ script.  The volume definitions are read-only, which means that they can only be changed in the template script, not in the **Dockerfile** or in the **docker run** command line. 

<table>
  <thead>
    <tr>
      <th colspan=2>
        Template Framework Volumes
      </th>
    </tr>
    <tr>
      <th>Volume</th>
      <th>Usage</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>VOL_LOCALTIME</td>
      <td>
         String containing the timezone volume definition.  
        <ul>
            <li>Read-only</li>
            <li>Initializes a setting in the 'Container Volume Mappings' (volframe) template field;
            <li>VOL_LOCALTIME="/etc/localtime:/etc/localtime:ro".
        </ul>
      </td>
    </tr>
    <tr>
      <td>VOL_MENU</td>
      <td>
        String containing the menu template host volume definition.  
        <ul>
            <li>Read-only</li>
            <li>Initializes a setting in the 'Container Volume Mappings' (volframe) template field;
            <li>VOL_MENU="${KPT_HOME}/.conf/docker:/menu".
        </ul>
      </td>
    </tr>
    <tr>
      <td>VOL_PULSE</td>
      <td>
        String containing the Pulse Audio (sound) volume definition.  
        <ul>
            <li>Read-only</li>
            <li>Initializes a setting in the 'Container Volume Mappings' (volframe) template field;
            <li>VOL_PULSE="/run/user/${KPT_UID}/pulse:/run/pulse".
        </ul>
      </td>
    </tr>
    <tr>
      <td>VOL_XAUTH</td>
      <td>
        String containing the x11 XAUTH volume definition.  
        <ul>
            <li>Read-only</li>
            <li>Initializes a setting in the 'Container Volume Mappings' (volframe) template field;
            <li>VOL_XAUTH="${XAUTH}:${XAUTH}".
        </ul>
      </td>
    </tr>
    <tr>
      <td>VOL_XSOCK</td>
      <td>
        String containing the x11 XSOCK volume definition.
        <ul>
             <li>Read-only</li>
             <li>Initializes a setting in the 'Container Volume Mappings' (volframe) template field;
             <li>VOL_XSOCK="${XSOCK}:${XSOCK}".
        </ul>
      </td>
    </tr>
  </tbody>
</table>  

____  
