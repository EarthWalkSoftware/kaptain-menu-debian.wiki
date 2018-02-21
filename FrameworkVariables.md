### Framework Environment Variables  
____  
The following environment variables are defined in the _kaptain-menu_ script and have the following meanings. 
 Many may be modified (as indicated) either in the _kaptain-menu_ script, or in the **docker run** command.  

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
        An array containing the command-line arguments to the kaptain application.
        <ul>
             <li>Read-only</li>
             <li>Initializes the setting of the 'Run-time Arguments' template field;
             <li>Defaults to empty.
        </ul>
      </td>
    </tr>
    <tr>
      <td>KPT_RUNTYPE</td>
      <td>
        The docker command to include in the generated command line.  
        <ul>
             <li>Read-write</li>
             <li>Should be one of 'run', 'exec', 'start', 'stop', or any other valid docker command;</li>
             <li>Initializes the setting of the 'startcommand' template field;</li>
             <li>Defaults to 'run'</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>KPT_HOME</td>
      <td>
        The docker user's home directory.
        <ul>
            <li>Read-write</li>
            <ul>
                <li>modify in the kaptain-menu-debian docker run command; or</li>
                <li>modify in the kaptain-menu script.</li>
            </ul>
            <li>Defaults to /home/${KPT_USER}.
        </ul>
      </td>
    </tr>
  </tbody>
</table>


