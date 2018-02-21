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
        An array containing the command-line arguments to be stored as options in the kaptain-menu application.
        <ul>
             <li>Read-only</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>KPT_RUNTYPE</td>
      <td>
        The type of docker execution.  One of run, exec, ...
        <ul>
            <li>Read-write</li>
            <ul>
                <li>modify in the docker run command; or</li>
                <li>modify in kaptain-menu script.</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>


