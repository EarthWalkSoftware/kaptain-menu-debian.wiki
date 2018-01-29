### kaptain-menu-debian Docker Tags
----
**docker pull** will pull the **latest** image by default.  The Docker **latest** tag is based on the GitHub **master** source, which is the development version, and quite possibly unstable.  Other Docker versions (or tags) can be selected on the Docker [Tags](https://hub.docker.com/r/earthwalksoftware/kaptain-menu-debian/tags/) page.  

The most stable Docker version is the _3-number tag_ (**2.x.x**) which ends in a **0** (2.x.**0**).  This is considered to be a _stable_ base tag. Otherwise it is a _patch_ to the base tag, and is designed to apply fixes or experimental features.  

When the fixes / features are _stable_, the middle number (**x**, above) is increased by **1** and the _last number_ is reset to **0**, indicating a _stable_ base tag.

Other GitHub source tags, if available, can be selected in the **Branch** selection box.
____
The following table shows the relationship between the current **docker** _tag_, the **kaptain-menu-debian** _tag_ and the **kaptain-debian** _tag_:  

<table>
  <thead>
    <tr>
      <th colspan=4>Tags</th>
    </tr>
    <tr>
      <th>docker tag</th>
      <th>kaptain-menu-debian</th>
      <th>kaptain-debian</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>latest</td>
      <td>2.0.1</td>
      <td>2.0.3</td>
    </tr>
    <tr>
      <td>2.0.1</td>
      <td>2.0.1</td>
      <td>2.0.3</td>
    </tr>
    <tr>
      <td>9.3</td>
      <td>2.0.0</td>
      <td>2.0.0</td>
    </tr>
  </tbody>
</table>  

**NOTES**:  
  - The GitHub **Master** branch is the source for the Docker **latest** tag.  
  - The **highest numbered** Docker tag (e.g. - _2.0.0_) is the same as the Docker **latest** tag.  
  - The **9.3** tag is the same as the **2.0.0** tag.

