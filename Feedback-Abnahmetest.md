[[_TOC_]]


# 1. Result

For conducting the acceptance test we have followed the given setup instructions in the Wiki. There are some details missing, e.g. on which port the database should be available. It was not possible to get the project to run with a Docker based database. The reason for this behaviour has not been determined, but it seems like this might be a configuration issue within the Spring project. Setup was otherwise unproblematic and straight forward.

The Spring backend seems well found and stable. Interactions have been quick and a vast majority of required functionality is provided. Without having done a code inspection, that part of the system seems very well implemented.

The frontend implementation is kept very basic. It is in most parts intuitive to use, but it does not have a very appealing look and there are a few minor bugs left (e.g. incorrect display of access point limits). There is lots of improvement for user friendliness. Due to the implementation of the frontend the system is almost unusable from mobile devices.

It has not been possible to establish a stable connection between accesspoint and sensorstation. A deeper code inspection has been carried out and major flaws within the accesspoint implementation have been discovered. With the current approach it does not seem possible to ever achieve a permanently stable connection between accesspoint and sensorstation, even if the minor bugs within the accesspoint are corrected. See the additional [chapter 8](Feedback-Abnahmetest#8-feedback-on-accesspoint-implementation) within this document for more details.

Summarized - the system seems to have a stable base (with a well working implementation of the backend), but there is room for improvement in the frontend components and need for improvement in the accesspoint and sensorstation component.

# 2. Functionality

## General Requirements
<table>
    <thead>
        <th>Requirement</th>
        <th>Status</th>
        <th>Comment</th>
    </thead>
    <tbody>
        <tr>
            <td>Everycone can look at sensor data in a customizable time interval</td>
            <td>Partial</td>
            <td>In the sensor data table you can can filter a date but not a time interval. Also date input field is not working</td>
        </tr>
        <tr>
            <td>Everyone can look at the pictures of a plant</td>
            <td>Partial</td>
            <td>Admin, User can only see one picture</td>
        </tr>
        <tr>
            <td>The gardener can look at the plants assigned to him</td>
            <td>Ok</td>
            <td></td>
        </tr>
        <tr>
            <td>One can scan the qr-code with a smartphone</td>
            <td>Ok</td>
            <td></td>
        </tr>
        <tr>
            <td>The admin can see connected devices on his dashboard</td>
            <td>Ok</td>
            <td></td>
        </tr>
        <tr>
            <td>Guest can upload and look at pictures of a plant</td>
            <td>Ok</td>
            <td></td>
        </tr>
        <tr>
            <td>The sensor station gives accoustical and optical alarms if there is an error or a value is above it's limit for to long</td>
            <td>Can't test</td>
            <td>The sensor station gave multiple different alarms while trying to connect it to the accesspoint, but aside from that no verification of sensorstation alarm was possible</td>
        </tr>
        <tr>
            <td>The sensor station can be put in paring mode via a button</td>
            <td>Ok</td>
            <td></td>
        </tr>
        <tr>
            <td>The sensor station only communicates with the paried device after pairing has completed</td>
            <td>Can't test</td>
            <td>Can't test because pairing with ap not working</td>
        </tr>
        <tr>
            <td>A sensor station should not be in pairing mode for more than 5 min</td>
            <td>Ok</td>
            <td></td>
        </tr> 
        <tr>
            <td>The intervall at which an accesspoint sends data to the backend should be configurable</td>
            <td>Ok</td>
            <td></td>
        </tr>
        <tr>
            <td>The threshold time for each limit should be configurable</td>
            <td>Ok</td>
            <td></td>
        </tr>
        <tr>
            <td>The admin can initiate the search for new sensor stations</td>
            <td>Ok</td>
            <td></td>
        </tr>
        <tr>
            <td>The access point uses a file called conf.yaml</td>
            <td>Ok</td>
            <td></td>
        </tr>
        <tr>
            <td>There exists a configuration script called configure which is executable via './configure'</td>
            <td>Ok</td>
            <td></td>
        </tr>
        <tr>
            <td>The configuration script includes the following values: [initial transfer intervall between access point and backend, the web address of the of the backend, a room name for the access point]</td>
            <td>Ok</td>
            <td></td>
        </tr>
        <tr>
            <td>In general every data displayed can be filtered and if applicable a timeframe can be specified </td>
            <td>Partial</td>
            <td>Filtering and sorting works but applying a date filter either doesn't work or the desired input for the filter is not self-explaining enough</td>
        </tr>
        <tr>
            <td>If sensor values are above / below their specified limit this should be clearly visible</td>
            <td>Ok</td>
            <td></td>
        </tr>
        <tr>
            <td>Sensor values are visible in a table</td>
            <td>Ok</td>
            <td></td>
        </tr>
    </tbody>
</table>

## Fault / Failure tolerance 
<table>
    <thead>
        <th>Fault</th>
        <th>Status</th>
        <th>Comment</th>
    </thead>
    <tbody>
       <tr>
            <td>Handle limited communication between accesspoint and sensorstation</td>
            <td>Can't test</td>
            <td></td>
       </tr> 
       <tr>
            <td>Unexpected restart of the access point</td>
            <td>No failure tolerance</td>
            <td>Manually restarting the Python script a valid failure tolerance. It should start automatically.</td>
       </tr>
       <tr>
            <td>Temporary loss of connectivity between accesspoint and backend</td>
            <td>Can't test</td>
            <td>The connection between accesspoint and backend seems to be re-established, but as it was not possible to connect to the real sensor stations, it was also not possible to verify that sensor data transfer to the backend would perform as desired.</td>
       </tr>
       <tr>
            <td>Short time failure of the central backend</td>
            <td>Can't test</td>
            <td>The connection between accesspoint and backend seems to be re-established, but as it was not possible to connect to the real sensor stations, it was also not possible to verify that sensor data transfer to the backend would perform as desired.</td>
       </tr>
       <tr>
            <td>Failure of the sensorstation</td>
            <td>Can't test</td>
            <td>It was not possible to connect to the sensorstation at all. Not tests regarding this issue have been performed.</td>
       </tr>
    </tbody>
</table>

## Use Cases
<table>
    <thead>
        <th>Use Case</th>
        <th>Status</th>
        <th>Comment</th>
    </thead>
    <tbody>
       <tr>
            <td>Admin should be able to see an audit log of the web app</td>
            <td>Ok</td>
            <td></td>
       </tr> 
       <tr>
            <td>Log files should be human readable with the most important information, so that an action from a user is traceable</td>
            <td>Partial</td>
            <td>Shows too little information. Just displaying that an admin changed something is not enough. There should be details included on what specifically was changed.</td>
       </tr>
       <tr>
            <td>Log files should be stored on the server</td>
            <td>Ok</td>
            <td></td>
       </tr>
       <tr>
            <td>Accesspoint should have log files</td>
            <td>Ok</td>
            <td></td>
       </tr>
       <tr>
            <td>The directory of the logs for accesspoint and backend should be configurable</td>
            <td>Ok</td>
            <td></td>
       </tr>
       <tr>
            <td>Arduino should play some tone on startup and after successfully connecting with an accesspoint</td>
            <td>Ok</td>
            <td>Upon the only successful connection attempt we think a tone was played. It was not possible to re-establish the connection afterwards.</td>
       </tr>
       <tr>
            <td>Displaying the error via the RGB led and the buzzer should be obvious</td>
            <td>Ok</td>
            <td></td>
       </tr>
       <tr>
            <td>Accesspoint should only communicate with the sensorstation when unlocked</td>
            <td>Can't test</td>
            <td></td>
       </tr>
       <tr>
            <td>Sensorstation should only communicate with an accesspoint when unlocked and paried with that device</td>
            <td>Can't test</td>
            <td></td>
       </tr>
       <tr>
            <td>Every graphical representation should be user friendly, have some sort of filtering and some sort of sorting according to time stamps</td>
            <td>Ok</td>
            <td>Not really user friendly, tables only show 3 rows when more space is available thus unneccessary table pages are created. Sometimes the exit button on tables is missing and you can't exit the table view with a key binding. 
            In the graph the text is unreadable. </td>
       </tr>
       <tr>
            <td>Obvious presentation of exceeded sensor limtis</td>
            <td>Ok</td>
            <td></td>
       </tr>
       <tr>
            <td><strong>Permissions are inherited. An admin can do everything a gardener can, a gardener can do everything a user can</strong></td>
            <td>Not implemented</td>
            <td>Gardener can't add plants that are not assigned to him into his dashboard. User, Admin can't see all pictures of a sensor station. </td>
       </tr>
    </tbody>
</table>

### Admin
<table>
    <thead>
        <th>Use Case</th>
        <th>Status</th>
        <th>Comment</th>
    </thead>
    <tbody>
        <tr>
            <td>Create, modify, delete users</td>
            <td>Ok</td>
            <td></td>
        </tr>
        <tr>
            <td>Have the rights of all other users</td>
            <td>Not implemented</td>
            <td>Can't manage photo gallery of a sensorstation</td>
        </tr>
        <tr>
            <td>Modify, delete sensorstations</td>
            <td>Ok</td>
            <td></td>
        </tr>
        <tr>
            <td>Every sensorstation has a uuid that can be printed out as a QR code</td>
            <td>Ok</td>
            <td></td>
        </tr>
        <tr>
            <td>"Create", modify, delete accesspoints</td>
            <td>Ok</td>
            <td></td>
        </tr>
        <tr>
            <td>Assign sensorstation to gardener</td>
            <td>Ok</td>
            <td></td>
        </tr>
    </tbody>
</table>

### Gardener
<table>
    <thead>
        <th>Use Case</th>
        <th>Status</th>
        <th>Comment</th>
    </thead>
    <tbody>
        <tr>
            <td>Can see the raw data of the assigned sensorstations</td>
            <td>Can't test</td>
            <td></td>
        </tr>
        <tr>
            <td>Can edit settings of assigned sensorstations</td>
            <td>Ok</td>
            <td></td>
        </tr>
        <tr>
            <td>Can edit the photo gallery of assigned sensorstations</td>
            <td>Partial</td>
            <td>Deleting photos is not possible</td>
        </tr>
    </tbody>
</table>

### User
<table>
    <thead>
        <th>Use Case</th>
        <th>Status</th>
        <th>Comment</th>
    </thead>
    <tbody>
        <tr>
            <td>Can scan a qr-code on the sensor station to get o the guest page where they can see every picture of this sensor station and upload a new one</td>
            <td>Ok</td>
            <td></td>
        </tr>
    </tbody>
</table>


### Guest 
<table>
    <thead>
        <th>Use Case</th>
        <th>Status</th>
        <th>Comment</th>
    </thead>
    <tbody>
        <tr>
            <td>Add an unlocked sensorstation to the dashboard to see the data presented as a graph</td>
            <td>Can't test</td>
            <td></td>
        </tr>
    </tbody>
</table>


# 3. Performance, Fault Tolerance and Stability
## Frontend
For the frontend the performance, fault tolerance and stability satisfy all aspects.
The webpages loaded well and in general the webpage is responsive.
The input fields also provide an appropriate error message on invalid input given the input is handled properly (access point interval).

## Backend - Access Point
Between the backend and the accesspoint there is a stable connection possible. Setting the data transfer interval to a value smaller than 20 seconds caused some automatic adjustments. This behaviour seemed slightly confusing.

## Access Point - Sensor Station
The connection between the sensorstation and the accesspoint was not testable. On 15 tries only one of them resulted in a connection between those components. Moments after the connection succeeded it broke down.
Therefore, no further testing was possible.


# 4. Usability
## Desktop
On the desktop version the navigation is easy and intuitive. The CSV components display the necessary information well. Maybe some more effort could have been put into CSS styling. The login page for example sometimes is in another theme as the rest of the pages.

## Mobile
Due to the lack of necessary JSF modifications the mobile version is unusable, since the whole page is just resized.

# 5. Test script
See [Test Script - g1t2](Feedback-Testdrehbuch)

The test script seems to cover major parts of the required functionality but the test instruction steps sometimes already contain expected outcome. This could be optimized. Also the expected outcome is not described in a lot of detail. For example - it is rather self explaining that when logging in as a user, it is expected to be logged in. But what should one expect to see displayed on the website? A dashboard? The own profile management? Etc.

# 6. More edge cases

<table>
    <tr>
        <th>Title</th><th>Description</th>
    </tr>
    <tr>
        <td>Admin can disable himself</td>
        <td>An admin can disable himself. He can thereafter not login anymore. If there is no other admin, the system is unusable. Also, even if the admin is disabled, he can still perform actions within the app, as long as he does not log out.</td>
    </tr>
    <tr>
        <td>Users/gardeners with assigned sensorstations can't be deleted</td>
        <td>It seems there is a foreign key constraint somewhere in your database, that prevents such deletions.</td>
    </tr>
</table>

# 7. More abnormalities

<table>
    <tr>
        <th>Title</th><th>Description</th>
    </tr>
    <tr>
        <td>Database specifications missing</td>
        <td>The quick start instructions for the webserver specify that a database shall by deployed, but important details are missing. What version of MySQL? On which port? Recommendation - provide a docker compose file for quick setup.</td>
    </tr>
    <tr>
        <td>File structure in repository</td>
        <td>Source code for the accesspoint and the sensorstation is nested in the Java project for the webserver. This is bad practice. Source for differenct components should be separated in different directories.</td>
    </tr>
    <tr>
        <td>Security Test tab</td>
        <td>There is still the tab Security Test from the skeleton project displayed in the webapp.</td>
    </tr>

</table>

# 8. Feedback on accesspoint implementation

As the accesspoint implementation makes use of the bleak package for handling BLE communication it is important to recognize, that bleak is not safe to use in multithreading applications, except when it is ensured, that all methods are only ever called from a single thread. There is three approaches on how to fix your implementation to stay within that limitations:
- Make use of the asyncio framework and use task pools or similar for handling multiple BLE interactions in parallel (recommended)
- Do not hold connections with your sensorstations but instead interact with them sequentially from a single thread (this will require major refactoring in your communications concept - not recommended therefore)
- Make the accesspoint implementation multiprocessed instead of multithreaded (bleak should be able to handle that, although this assumption is unverified - not recommended therefore)

Even with per-documentation usage of bleak you are likely to run into sporadical issues with the system's underlying Bluetooth service. Precise and correct exception handling (combined with a retry pattern where needed) is the key to establishing stable performance. A thorough review of your codebase is required for that. The frequent use of generic try-except blocks (catching all exceptions without differentiation) is considered bad practice. Narrowing down the exceptions to catch will help in achieving the desired system behaviour. Catching generic exceptions should only be done in very specific and well thought out cases.

There are multiple typos in your codebase, e.g. within the method `calculate_limit(...)` within `dbconnection.py` (brackets missing in calculation of return value), that should have been discovered during unit testing. Unit testing in Python is simple and low effort (personal recommendation - use the pytest framework in combination with Coverage.py). Setting up meaningful unit tests will help you achieve the desired performance.

# 9. Tabulation of identified deficiencies

<table>
    <tr>
        <th>No.</th><th>Summary</th><th>Classification</th>
    </tr>
    <tr>
        <th colspan=3>Test script</th>
    </tr>
    <tr>
        <td>1</td><td>Create user - confirmation with ENTER clears dialogue</td><td>Cosmetical</td>
    </tr>
    <tr>
        <td>2</td><td>Upload picture - display size changes ofter multiple uploads, random display order</td><td>Cosmetical</td>
    </tr>
    <tr>
        <td>3</td><td>Upload picture with wrong filetype - typo in pop-up dialogue</td><td>Cosmetical</td>
    </tr>
    <tr>
        <td>4</td><td>Upload picture via QR code - no mentioning of required firewall setup, formatting issues</td><td>Medium</td>
    </tr>
    <tr>
        <td>5</td><td>Connect sensor station - not stable, no success after multiple re-tries</td><td>Unusable</td>
    </tr>
    <tr>
        <td>6</td><td>Unexpected restart of accesspoint - no connection to sensorstation possible, restart requries manual action</td><td>Unusable</td>
    </tr>
    <tr>
        <td>7</td><td>Power loss sensorstation - no connection to sensorstation possible</td><td>Unusable</td>
    </tr>
    <tr>
        <td>8</td><td>Assignment of wrong user to sensorstation - Existing user reported as non-existent, if no gardener</td><td>Cosmetical</td>
    </tr>
    <tr>
        <td>9</td><td>Register new accesspoint - accesspoint is registered but not displayed in the given tab (dashboard), seems like test description issue</td><td>Medium</td>
    </tr>
    <tr>
        <td>10</td><td>Edit accesspoint - no information to user that transfer interval is automaticall adjusted by 20 seconds (and does not conform with the entered interval)</td><td>Big</td>
    </tr>
    <tr>
        <td>11</td><td>Access logs via web interface - logs do not contain valuable information</td><td>Big</td>
    </tr>
    <tr>
        <td>12</td><td>Access logs via file - logs do not contain valuable information (use case of manually inspecting log files might not make sense for non-IT admin)</td><td>Medium</td>
    </tr>
    <tr>
        <td>13</td><td>Access plant data - dark font color used on dark background makes displayed information unreadable</td><td>Medium</td>
    </tr>
    <tr>
        <td>14</td><td>Edit interval - no upper limitation of value, no unit given (minutes, seconds, etc.?)</td><td>Medium</td>
    </tr>
    <tr>
        <td>15</td><td>Edit sensorstation - test description does not seem correct, identical to previous test case</td><td>Medium</td>
    </tr>
    <tr>
        <td>16</td><td>Output alarm - no connection to sensorstation possible</td><td>Unusable</td>
    </tr>
    <tr>
        <td>17</td><td>Cancel alarm - no connection to sensorstation possible</td><td>Unusable</td>
    </tr>
    <tr>
        <th colspan=3>General requirements</th>
    </tr>
    <tr>
        <td>18</td><td>Look at sensor data in customizable interval - date can (theoretically - does not work) be set, time cannot be set</td><td>Partial implementation</td>
    </tr>
    <tr>
        <td>19</td><td>Everyone can look at the pictures of a plant - admins and users can only see one picture</td><td>Partial implementation</td>
    </tr>
    <tr>
        <th colspan=3>Fault/failure tolerance</th>
    </tr>
    <tr>
        <td>20</td><td>Unexpected restart of accesspoint - requires manual interaction</td><td>No tolerance</td>
    </tr>
    <tr>
        <th colspan=3>Use cases</th>
    </tr>
    <tr>
        <td>21</td><td>Log files should be human-readable - do not contain valuable information</td><td>Partial implementation</td>
    </tr>
    <tr>
        <td>22</td><td>Permission inheritance (user -> gardener -> admin) - gardeners do not have personal dashboard, admins can't see all pictures, etc.</td><td>Not implemented</td>
    </tr>
    <tr>
        <td>23</td><td>Delete photos as gardener - not possible</td><td>Not implemented</td>
    </tr>
    <tr>
        <th colspan=3>Other</th>
    </tr>
    <tr>
        <td>24</td><td>Accessibility from mobile device - website is basically not usable from mobile devices</td><td>-</td>
    </tr>
    <tr>
        <td>25</td><td>Admin can disable himself</td><td>-</td>
    </tr>
    <tr>
        <td>26</td><td>Users/gardeneres with assigned sensorstations can't be deleted</td><td>-</td>
    </tr>
    <tr>
        <td>27</td><td>Details for database setup missing (port, version, etc.)</td><td>-</td>
    </tr>
    <tr>
        <td>28</td><td>File structure of repository - Java project contains also Python and C code, separate!</td><td>-</td>
    </tr>
    <tr>
        <td>29</td><td>Security test tab from skeleton project still visible</td><td>-</td>
    </tr>
    <tr>
        <td>30</td><td>Accesspoint implementation - bleak is not multi-threading safe</td><td>-</td>
    </tr>
</table>