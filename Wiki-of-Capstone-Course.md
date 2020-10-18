# Business Problem and Introduction
<p>There were 194,673 reported collisions between 2004 and 2020 in the Seattle Metropolitan Area. There is an opportunity to review common characteristics, including the time of day, weather, road and lighting conditions, geographic location, types of vehicles involved, presence of impairment by drugs or alcohol of individuals involved, among other factors to determine the severity of bodily harm of the individuals involved in the associated collisions via a predictive model. </p>
<p>The ultimate goal will be to compile a set of data and an associated predictive model that will include areas with similar data collection procedures throughout the United States and other international locations. This model and related predictions can be a basis to create a data feed that leverages geofencing to alert users of common GPS direction apps (Google Maps, Waze, Apple Maps) about potential dangers they face traveling in their present location.  </p>

# Data Overview
<p>The data to be leveraged is provided by the SDOT Traffic Management Division, Traffic Records Group. The date range of the 194,673 collision ranges from January 1st, 2004 to May 5th, 2020. 36 descriptive variables will be leveraged to predict the level of severity of the collision.</p>


<table width="468">
<tbody>
<tr>
<td width="156">
<p>Attribute/Feature</p>
</td>
<td width="312">
<p>Description</p>
</td>
</tr>
<tr>
<td width="156">
<p>WEATHER</p>
</td>
<td width="312">
<p>A description of the weather conditions during the time of the collision.</p>
</td>
</tr>
<tr>
<td width="156">
<p>ROADCOND</p>
</td>
<td width="312">
<p>The condition of the road during the collision.</p>
</td>
</tr>
<tr>
<td width="156">
<p>LIGHTCOND</p>
</td>
<td width="312">
<p>The light conditions during the collision.</p>
</td>
</tr>
<tr>
<td width="156">
<p>PEDROWNOTGRNT</p>
</td>
<td width="312">
<p>Whether or not the pedestrian right of way was not granted. (Y/N)</p>
</td>
</tr>
<tr>
<td width="156">
<p>SDOTCOLNUM</p>
</td>
<td width="312">
<p>A number given to the collision by SDOT.</p>
</td>
</tr>
<tr>
<td width="156">
<p>SPEEDING</p>
</td>
<td width="312">
<p>Whether or not speeding was a factor in the collision. (Y/N)</p>
</td>
</tr>
<tr>
<td width="156">
<p>ST_COLCODE</p>
</td>
<td width="312">
<p>A code provided by the state that describes the collision.</p>
</td>
</tr>
<tr>
<td width="156">
<p>ST_COLDESC</p>
</td>
<td width="312">
<p>A description that corresponds to the state&rsquo;s coding designation.</p>
</td>
</tr>
<tr>
<td width="156">
<p>SEGLANEKEY</p>
</td>
<td width="312">
<p>A key for the lane segment in which the collision occurred.</p>
</td>
</tr>
<tr>
<td width="156">
<p>CROSSWALKKEY</p>
</td>
<td width="312">
<p>A key for the crosswalk at which the collision occurred.</p>
</td>
</tr>
<tr>
<td width="156">
<p>HITPARKEDCAR</p>
</td>
<td width="312">
<p>Whether or not the collision involved hitting a parked car. (Y/N)</p>
</td>
</tr>
<tr>
<td width="156">
<p>LOCATION</p>
</td>
<td width="312">
<p>Description of the general location of the collision</p>
</td>
</tr>
<tr>
<td width="156">
<p>SEVERITYCODE</p>
</td>
<td width="312">
<p>A code that corresponds to the severity of the</p>
</td>
</tr>
<tr>
<td width="156">
<p>SEVERITYDESC</p>
</td>
<td width="312">
<p>A detailed description of the severity of the collision</p>
</td>
</tr>
<tr>
<td width="156">
<p>COLLISIONTYPE</p>
</td>
<td width="312">
<p>Collision type</p>
</td>
</tr>
<tr>
<td width="156">
<p>PERSONCOUNT</p>
</td>
<td width="312">
<p>The total number of people involved in the collision</p>
</td>
</tr>
<tr>
<td width="156">
<p>PEDCOUNT</p>
</td>
<td width="312">
<p>The number of pedestrians involved in the collision. This is entered by the state.</p>
</td>
</tr>
<tr>
<td width="156">
<p>PEDCYLCOUNT</p>
</td>
<td width="312">
<p>The number of bicycles involved in the collision. This is entered by the state.</p>
</td>
</tr>
<tr>
<td width="156">
<p>VEHCOUNT</p>
</td>
<td width="312">
<p>The number of vehicles involved in the collision. This is entered by the state.</p>
</td>
</tr>
<tr>
<td width="156">
<p>INJURIES</p>
</td>
<td width="312">
<p>The number of total injuries in the collision. This is entered by the state.</p>
</td>
</tr>
<tr>
<td width="156">
<p>SERIOUSINJURIES</p>
</td>
<td width="312">
<p>The number of serious injuries in the collision. This is entered by the state.</p>
</td>
</tr>
<tr>
<td width="156">
<p>FATALITIES</p>
</td>
<td width="312">
<p>The number of fatalities in the collision. This is entered by the state.</p>
</td>
</tr>
<tr>
<td width="156">
<p>INCDATE</p>
</td>
<td width="312">
<p>The date of the incident.</p>
</td>
</tr>
<tr>
<td width="156">
<p>INCDTTM</p>
</td>
<td width="312">
<p>The date and time of the incident.</p>
</td>
</tr>
<tr>
<td width="156">
<p>JUNCTIONTYPE</p>
</td>
<td width="312">
<p>Category of junction at which collision took place</p>
</td>
</tr>
<tr>
<td width="156">
<p>SDOT_COLCODE</p>
</td>
<td width="312">
<p>A code given to the collision by SDOT.</p>
</td>
</tr>
<tr>
<td width="156">
<p>SDOT_COLDESC</p>
</td>
<td width="312">
<p>A description of the collision corresponding to the collision code.</p>
</td>
</tr>
<tr>
<td width="156">
<p>INATTENTIONIND</p>
</td>
<td width="312">
<p>Whether or not collision was due to inattention. (Y/N)</p>
</td>
</tr>
<tr>
<td width="156">
<p>UNDERINFL</p>
</td>
<td width="312">
<p>Whether or not a driver involved was under the influence of drugs or alcohol.</p>
</td>
</tr>
<tr>
<td width="156">
<p>OBJECTID</p>
</td>
<td width="312">
<p>ESRI unique identifier</p>
</td>
</tr>
<tr>
<td width="156">
<p>SHAPE</p>
</td>
<td width="312">
<p>ESRI geometry field</p>
</td>
</tr>
<tr>
<td width="156">
<p>INCKEY</p>
</td>
<td width="312">
<p>A unique key for the incident</p>
</td>
</tr>
<tr>
<td width="156">
<p>COLDETKEY</p>
</td>
<td width="312">
<p>Secondary key for the incident</p>
</td>
</tr>
<tr>
<td width="156">
<p>ADDRTYPE</p>
</td>
<td width="312">
<p>Collision address type: Alley, Block, Intersection</p>
</td>
</tr>
<tr>
<td width="156">
<p>INTKEY</p>
</td>
<td width="312">
<p>Key that corresponds to the intersection associated with a collision</p>
</td>
</tr>
</tbody>
</table>


