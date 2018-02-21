### Dockerfile Environment Variables  
____  
The following environment variables are defined in the _Dockerfile_ and may be set as indicated either in the _Dockerfile_, or in the **docker run** command.  


<table>
  <thead>
    <tr>
    <th colspan=2>
      Dockerfile Environment Variables
    </th>
    <tr>
      <th>Variable Name</th>
      <th>Usage</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>KPT_DEFMENU</td>
      <td>The name of the default menu to use if KPT_MENU is empty. <br><ul><li>Defaults to "kaptain-template-menu.kpt"</ul></td>
    </tr>
    <tr>
      <td>KPT_FILE</td>
      <td>The name of the output file.<br><ul><li>Defaults to $KPT_MENU.</ul></td>
    </tr>
    <tr>
      <td>KPT_HOME</td>
      <td>The menu user's home directory.<br><ul><li>Defaults to "/home/${KPT_USER}".</ul></td>
    </tr>
    <tr>
      <td>KPT_MENU</td>
      <td>The name of the menu template file.<br><ul><li>Defaults to empty.</ul></td>
    </tr>
    <tr>
      <td>KPT_OPTIONS</td>
      <td>A quoted string containing command-line options to pass to the kaptain application.<br><ul><li>Defaults to empty.</ul></td>
    </tr>
    <tr>
      <td>KPT_RUNTYPE</td>
      <td>The type of docker command: run, exec, ... .<br><ul><li>Defaults to "run".</ul></td>
    </tr>
    <tr>
      <td>KPT_TEST</td>
      <td>Set to 1 to enable kaptain test mode.<br><ul><li>Defaults to "0".</ul></td>
    </tr>
    <tr>
      <td>KPT_UID</td>
      <td>User id of the menu user.<br><ul><li>Defaults to "1000".</ul></td>
    </tr>
    <tr>
      <td>KPT_USER</td>
      <td>The name of the menu user.<br><ul><li>Defaults to "kpt".</ul></td>
    </tr>
  </body>
</table>  

____

