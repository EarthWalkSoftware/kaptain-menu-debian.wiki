### Dockerfile Environment Variables  
____  
The following environment variables are defined in the _Dockerfile_ and may be set as indicated either in the _Dockerfile_, or in the **docker run** command.  

<dl>

  <dt>KPT_DEFMENU</dt>
    <dd>The name of the default menu to use if KPT_MENU is empty. <br>Defaults to "kaptain-template-menu.kpt"</dd>

  <dt>KPT_FILE</dt>
    <dd>The name of the output file.<br>Defaults to $KPT_MENU.</dd>

  <dt>KPT_HOME</dt>
    <dd>The menu user's home directory.<br>Defaults to "/home/kpt".</dd>

  <dt>KPT_MENU</dt>
    <dd>The name of the menu template file.<br>Defaults to empty.</dd>

  <dt>KPT_OPTIONS</dt>
    <dd>A quoted string containing command-line options to pass to the kaptain application.<br>Defaults to empty.</dd>

  <dt>KPT_RUNTYPE</dt>
    <dd>The type of docker command: run, exec, ... .<br>Defaults to "run".</dd>

  <dt>KPT_TEST</dt>
    <dd>Set to 1 to enable kaptain test mode.<br>Defaults to "0".</dd>

  <dt>KPT_UID</dt>
    <dd>User id of the menu user.<br>Defaults to "1000".</dd>

  <dt>KPT_USER</dt>
    <dd>The name of the menu user.<br>Defaults to "kpt".</dd>

</dl>  

____

