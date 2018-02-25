## Template Definitions

The _docker-template-sample.ktd_ contains the template definitions to customize the settings in the _docker-template-sample.kpt_ file.  
  
### Template Environment Definitions  

The following **environment variables** are defined in the _docker-template-sample.ktd_ script and have the following meanings. 

<table>
  <thead>
    <tr>
      <th colspan=2>
        Template Environment Definitions
      </th>
    </tr>
    <tr>
      <th>Variable Name</th>
      <th>Usage</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>TEMPL_CTITLE</td>
      <td>
        A string containing the title to display at the top of the page.  
        <ul>
            <li>Default value: TEMPL_CTITLE="Configure the docker container."</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>TEMPL_RTITLE</td>
      <td>
        A string containing the title to display for the docker image name, runtype, and options selection.  
        <ul>
            <li>Default value: TEMPL_RTITLE="Run the docker container."</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td colspan=2>
        &nbsp;
      </td>
    </tr>
    <tr>
      <td>TEMPL_USER</td>
      <td>
        A string representing the docker container user name.  
        <ul>
            <li>Default value: TEMPL_USER="${KPT_USER}"</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>TEMPL_UID</td>
      <td>
        A string representing the docker container user id.  
        <ul>
            <li>Default value: TEMPL_UID="${KPT_UID}"</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td colspan=2>
        &nbsp;
      </td>
    </tr>
    <tr>
      <td>TEMPL_IMAGE</td>
      <td>
        A string representing the docker image name.  
        <ul>
            <li>Default value: TEMPL_PCKG="${TEMPL_REPO}/${TEMPL_PCKG}:${TEMPL_VERS}"</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>TEMPL_PCKG</td>
      <td>
        A string representing the generic name of the package to run.  
        <ul>
            <li>Default value: TEMPL_PCKG="${KPT_PKG}"</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>TEMPL_REPO</td>
      <td>
        A string representing the docker container repository name.  
        <ul>
            <li>Default value: TEMPL_REPO=""</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>TEMPL_NAME</td>
      <td>
        A string representing the docker container name.  
        <ul>
            <li>Default value: TEMPL_NAME="${TEMPL_PCKG}"</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>TEMPL_VERS</td>
      <td>
        A string representing the docker container version.  
        <ul>
            <li>Default value: TEMPL_VERS="latest"</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td colspan=2>
        &nbsp;
      </td>
    </tr>
    <tr>
      <td>TEMPL_HOME</td>
      <td>
        A string representing the user's home folder in the docker container.  
        <ul>
            <li>Default value: TEMPL_HOME="/root"</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>  

____  

### Template Volume Definitions  

The following **volume mappings** are defined in the _docker-template-sample.ktd_ script and have the following meanings:  

<table>
  <thead>
    <tr>
      <th colspan=2>
        Template Volume Definitions
      </th>
    </tr>
    <tr>
      <th>Volume Name</th>
      <th>Mapping</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>VOL_BIN</td>
      <td>
        A string representing the /userbin external mapping.  
        <ul>
            <li>Default value: VOL_BIN="${KPT_HOME}/bin:/userbin"</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>VOL_DATA</td>
      <td>
        A string representing the configuration directory to docker host configuration directory mapping.  
        <ul>
            <li>Default value: VOL_DATA="${KPT_HOME}/.config/${TEMPL_NAME}:${TEMPL_HOME}/.config/${TEMPL_NAME}"</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>VOL_DOWNLOADS</td>
      <td>
        A string representing the download directory to docker host download directory mapping.  
        <ul>
            <li>Default value: VOL_DOWNLOADS="${KPT_HOME}/Downloads/docker:${TEMPL_HOME}/Downloads"</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>  

____  

### Template Device Definitions  

The following **device mappings** are defined in the _docker-template-sample.ktd_ script and have the following meanings. 

<table>
  <thead>
    <tr>
      <th colspan=2>
        Template Device Definitions
      </th>
    </tr>
    <tr>
      <th>Device Name</th>
      <th>Mapping</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>TEMPL_DEV0 <br>...<br>TEMPL_DEVn</td>
      <td>
        A string mapping available docker host devices to docker container devices.  
        <ul>
            <li>Default value: TEMPL_DEVn="${device}:${device}"</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>TEMPL_DEV(n+1)</td>
      <td>
        A string mapping the docker host graphics device (/dev/dri) to the docker container graphics device.  
        <ul>
            <li>Default value: TEMPL_DEV(n+1)="/dev/dri:/dev/dri"</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>  

____  
