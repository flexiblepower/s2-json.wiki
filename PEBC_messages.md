# PEBC message reference

Version: 0.0.2-beta

# Overview

| Messages sent by RM | Messages sent by CEM | Data structures used in messages |
| --- | --- | --- |
| <a href="#handshake">Handshake</a><br /><a href="#powermeasurement">PowerMeasurement</a><br /><a href="#receptionstatus">ReceptionStatus</a><br /><a href="#instructionstatusupdate">InstructionStatusUpdate</a><br /><a href="#powerforecast">PowerForecast</a><br /><a href="#resourcemanagerdetails">ResourceManagerDetails</a><br /><a href="#pebcpowerconstraints">PEBC.PowerConstraints</a><br /><a href="#pebcenergyconstraint">PEBC.EnergyConstraint</a><br /><a href="#revokeobject">RevokeObject</a><br /><a href="#sessionrequest">SessionRequest</a><br /> | <a href="#handshake">Handshake</a><br /><a href="#handshakeresponse">HandshakeResponse</a><br /><a href="#selectcontroltype">SelectControlType</a><br /><a href="#receptionstatus">ReceptionStatus</a><br /><a href="#pebcinstruction">PEBC.Instruction</a><br /><a href="#revokeobject">RevokeObject</a><br /><a href="#sessionrequest">SessionRequest</a><br /> | <a href="#id">ID</a><br /><a href="#duration">Duration</a><br /><a href="#currency">Currency</a><br /><a href="#sessionrequesttype">SessionRequestType</a><br /><a href="#revokableobjects">RevokableObjects</a><br /><a href="#energymanagementrole">EnergyManagementRole</a><br /><a href="#receptionstatusvalues">ReceptionStatusValues</a><br /><a href="#powervalue">PowerValue</a><br /><a href="#powerforecastvalue">PowerForecastValue</a><br /><a href="#numberrange">NumberRange</a><br /><a href="#role">Role</a><br /><a href="#powerforecastelement">PowerForecastElement</a><br /><a href="#pebcallowedlimitrange">PEBC.AllowedLimitRange</a><br /><a href="#pebcpowerenvelope">PEBC.PowerEnvelope</a><br /><a href="#pebcpowerenvelopeelement">PEBC.PowerEnvelopeElement</a><br /><a href="#roletype">RoleType</a><br /><a href="#commodity">Commodity</a><br /><a href="#commodityquantity">CommodityQuantity</a><br /><a href="#instructionstatus">InstructionStatus</a><br /><a href="#controltype">ControlType</a><br /><a href="#pebcpowerenvelopelimittype">PEBC.PowerEnvelopeLimitType</a><br /><a href="#pebcpowerenvelopeconsequencetype">PEBC.PowerEnvelopeConsequenceType</a><br /> |

## PEBC messages

### SelectControlType

<table>
  <tr><th>Type</th><td>Object</td></tr>
  <tr><th>Sent by</th><td>CEM</td></tr>
  <tr><th>Description</th><td>Instruction from the CEM to activate the indicated ControlType.</td></tr>
  <tr><th>Preconditions</th><td><ul><li>Session status is "Initialized"</li></ul></td></tr>
  <tr><th>Trigger</th><td>CEM decides which ControlType it wants to use to control the resource. Usually it is sent immediately after receiving the ResourceManagerDetails.</td></tr>
  <tr><th>JSON Schema</th><td><a href="https://github.com/flexiblepower/s2-ws-json/blob/main/s2-json-schema/messages/SelectControlType.schema.json">https://github.com/flexiblepower/s2-ws-json/blob/main/s2-json-schema/messages/SelectControlType.schema.json</a></td></tr>
</table>

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| message_type | string | yes | Fixed value "SelectControlType" |
| message_id | [ID](#id) | yes | Identifier for this message |
| control_type | [ControlType](#controltype) | yes | The ControlType to activate. Must be one of the available ControlTypes as defined in the ResourceManagerDetails |


### SessionRequest

<table>
  <tr><th>Type</th><td>Object</td></tr>
  <tr><th>Sent by</th><td>RM and CEM</td></tr>
  <tr><th>Description</th><td>Request to the other endpoint to restart or to terminate the WebSockes session</td></tr>
  <tr><th>Preconditions</th><td><ul><li>Session status is "Initialized" or a ControlType is activated</li></ul></td></tr>
  <tr><th>Trigger</th><td>One of the endpoints shuts down or an error has occured (also see ReceptionStatusValues).</td></tr>
  <tr><th>JSON Schema</th><td><a href="https://github.com/flexiblepower/s2-ws-json/blob/main/s2-json-schema/messages/SessionRequest.schema.json">https://github.com/flexiblepower/s2-ws-json/blob/main/s2-json-schema/messages/SessionRequest.schema.json</a></td></tr>
</table>

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| message_type | string | yes | Fixed value "SessionRequest" |
| message_id | [ID](#id) | yes | Identifier for this message |
| request | [SessionRequestType](#sessionrequesttype) | yes | The type of request |
| diagnostic_label | string | no | Optional field for a human readible descirption for debugging purposes |


### RevokeObject

<table>
  <tr><th>Type</th><td>Object</td></tr>
  <tr><th>Sent by</th><td>RM and CEM</td></tr>
  <tr><th>Description</th><td>Message to indicate that a previously sent message is no longer valid and should be forgotten</td></tr>
  <tr><th>Preconditions</th><td><ul><li>A ControlType is activated</li><li>Message from "object_type" with "object_id" was sent earlier</li></ul></td></tr>
  <tr><th>Trigger</th><td>The message that is being revoked is no longer valid. For example, when a resource is no longer flexible a SystemDescription message can be revoked.</td></tr>
  <tr><th>JSON Schema</th><td><a href="https://github.com/flexiblepower/s2-ws-json/blob/main/s2-json-schema/messages/RevokeObject.schema.json">https://github.com/flexiblepower/s2-ws-json/blob/main/s2-json-schema/messages/RevokeObject.schema.json</a></td></tr>
</table>

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| message_type | string | yes | Fixed value "RevokeObject" |
| message_id | [ID](#id) | yes | Identifier for this message |
| object_type | [RevokableObjects](#revokableobjects) | yes | The type of object that needs to be revoked |
| object_id | [ID](#id) | yes | The ID of object that needs to be revoked |


### Handshake

<table>
  <tr><th>Type</th><td>Object</td></tr>
  <tr><th>Sent by</th><td>RM and CEM</td></tr>
  <tr><th>Description</th><td>Initial message sent by both parties used to agree on the roles (CEM and RM) and the version of the protocol used</td></tr>
  <tr><th>Preconditions</th><td><ul><li>Session status is "WebSocket connected"</li></ul></td></tr>
  <tr><th>Trigger</th><td>The WebSocket has been connected</td></tr>
  <tr><th>JSON Schema</th><td><a href="https://github.com/flexiblepower/s2-ws-json/blob/main/s2-json-schema/messages/Handshake.schema.json">https://github.com/flexiblepower/s2-ws-json/blob/main/s2-json-schema/messages/Handshake.schema.json</a></td></tr>
</table>

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| message_type | string | yes | Fixed value "Handshake" |
| message_id | [ID](#id) | yes | Identifier for this message |
| role | [EnergyManagementRole](#energymanagementrole) | yes | The role of the sender of this message |
| supported_protocol_versions | array of string | no | Protocol versions supported by the sender of this message. This field is mandatory for the RM, but optional for the CEM. |


### HandshakeResponse

<table>
  <tr><th>Type</th><td>Object</td></tr>
  <tr><th>Sent by</th><td>CEM</td></tr>
  <tr><th>Description</th><td>Response from the CEM to the Handshake message to confirm the version of the protocol used</td></tr>
  <tr><th>Preconditions</th><td><ul><li>Session status is "WebSocket connected"</li><li>RM has sent a Handshake</li></ul></td></tr>
  <tr><th>Trigger</th><td>Immedately sent after a Handshake has been received</td></tr>
  <tr><th>JSON Schema</th><td><a href="https://github.com/flexiblepower/s2-ws-json/blob/main/s2-json-schema/messages/HandshakeResponse.schema.json">https://github.com/flexiblepower/s2-ws-json/blob/main/s2-json-schema/messages/HandshakeResponse.schema.json</a></td></tr>
</table>

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| message_type | string | yes | Fixed value "HandshakeResponse" |
| message_id | [ID](#id) | yes | Identifier for this message |
| selected_protocol_version | string | yes | The protocol version the CEM selected for this session |


### ResourceManagerDetails

<table>
  <tr><th>Type</th><td>Object</td></tr>
  <tr><th>Sent by</th><td>RM</td></tr>
  <tr><th>Description</th><td>Message in which the CEM is informed about static properties of the resource</td></tr>
  <tr><th>Preconditions</th><td><ul><li>Session status is "Initialized"</li></ul></td></tr>
  <tr><th>Trigger</th><td>Sent immediately by the RM after the session has been initialized.</td></tr>
  <tr><th>JSON Schema</th><td><a href="https://github.com/flexiblepower/s2-ws-json/blob/main/s2-json-schema/messages/ResourceManagerDetails.schema.json">https://github.com/flexiblepower/s2-ws-json/blob/main/s2-json-schema/messages/ResourceManagerDetails.schema.json</a></td></tr>
</table>

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| message_type | string | yes | Fixed value "ResourceManagerDetails" |
| message_id | [ID](#id) | yes | Identifier for this message |
| resource_id | [ID](#id) | yes | Identifier of the Resource Manager. Must be unique within the scope of the CEM. |
| name | string | no | Human readable name given by user |
| roles | array of [Role](#role) | yes | Each Resource Manager provides one or more energy Roles |
| manufacturer | string | no | Name of Manufacturer |
| model | string | no | Name of the model of the device (provided by the manufacturer) |
| serial_number | string | no | Serial number of the device (provided by the manufacturer) |
| firmware_version | string | no | Version identifier of the firmware used in the device (provided by the manufacturer) |
| instruction_processing_delay | [Duration](#duration) | yes | The average time the combination of Resource Manager and HBES/BACS/SASS or (Smart) device needs to process and execute an instruction |
| available_control_types | array of [ControlType](#controltype) | yes | The control types supported by this Resource Manager. |
| currency | [Currency](#currency) | no | Currency to be used for all information regarding costs. Mandatory if cost information is published. |
| provides_forecast | boolean | yes | Indicates whether the ResourceManager is able to provide PowerForecasts |
| provides_power_measurement_types | array of [CommodityQuantity](#commodityquantity) | yes | Array of all CommodityQuantities that this Resource Manager can provide measurements for.  |


### PowerMeasurement

<table>
  <tr><th>Type</th><td>Object</td></tr>
  <tr><th>Sent by</th><td>RM</td></tr>
  <tr><th>Description</th><td>Message to inform the CEM about new values of the power exchanged between the resource and the grid</td></tr>
  <tr><th>Preconditions</th><td><ul><li>Session status is "Initialized" or a ControlType is activated</li><li>ResourceManagerDetails was sent to CEM</li><li>The array "provides_power_measurement_types" in the ResourceManagerDetails message was not empty</li></ul></td></tr>
  <tr><th>Trigger</th><td>Sent when the power value has changed significantely (what a significant change is is determined by the RM). Can also be sent immedately after the session has been initialized, or when the RM receives its first measurement from the device or sensor.</td></tr>
  <tr><th>JSON Schema</th><td><a href="https://github.com/flexiblepower/s2-ws-json/blob/main/s2-json-schema/messages/PowerMeasurement.schema.json">https://github.com/flexiblepower/s2-ws-json/blob/main/s2-json-schema/messages/PowerMeasurement.schema.json</a></td></tr>
</table>

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| message_type | string | yes | Fixed value "PowerMeasurement" |
| message_id | [ID](#id) | yes | Identifier for this message |
| measurement_timestamp | date-time (string) | yes | Timestamp when PowerValues were measured. |
| values | array of [PowerValue](#powervalue) | yes | Array of measured PowerValues. Must contain at least one item and at most one item per ‘commodity_quantity’ (defined inside the PowerValue). |


### ReceptionStatus

<table>
  <tr><th>Type</th><td>Object</td></tr>
  <tr><th>Sent by</th><td>RM and CEM</td></tr>
  <tr><th>Description</th><td>Message to inform the other endpoint if a messages was received and processed successfully</td></tr>
  <tr><th>Preconditions</th><td><ul><li>A message with message_id "subject_message_id" was sent by the other endpoint</li></ul></td></tr>
  <tr><th>Trigger</th><td>Sent immediatly when a message has been received and processed</td></tr>
  <tr><th>JSON Schema</th><td><a href="https://github.com/flexiblepower/s2-ws-json/blob/main/s2-json-schema/messages/ReceptionStatus.schema.json">https://github.com/flexiblepower/s2-ws-json/blob/main/s2-json-schema/messages/ReceptionStatus.schema.json</a></td></tr>
</table>

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| message_type | string | yes | Fixed value "ReceptionStatus" |
| message_id | [ID](#id) | yes | Identifier for this message |
| subject_message_id | [ID](#id) | yes | The message this ReceptionStatus refers to |
| status | [ReceptionStatusValues](#receptionstatusvalues) | yes | Enumeration of status values |
| diagnostic_label | string | no | Diagnostic label that can be used to provide additional information for debugging. However, not for HMI purposes. |


### InstructionStatusUpdate

<table>
  <tr><th>Type</th><td>Object</td></tr>
  <tr><th>Sent by</th><td>RM</td></tr>
  <tr><th>Description</th><td>Message to inform the CEM about the status of an instruction that is being processed by the RM</td></tr>
  <tr><th>Preconditions</th><td><ul><li>A ControlType is activated</li><li>An instruction message with id "instruction" id was sent by the CEM</li></ul></td></tr>
  <tr><th>Trigger</th><td>Sent immediatly by the RM when the status of an instruction has changed (see InstructionStatus).</td></tr>
  <tr><th>JSON Schema</th><td><a href="https://github.com/flexiblepower/s2-ws-json/blob/main/s2-json-schema/messages/InstructionStatusUpdate.schema.json">https://github.com/flexiblepower/s2-ws-json/blob/main/s2-json-schema/messages/InstructionStatusUpdate.schema.json</a></td></tr>
</table>

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| message_type | string | yes | Fixed value "InstructionStatusUpdate" |
| message_id | [ID](#id) | yes | Identifier for this message |
| instruction_id | [ID](#id) | yes | ID of this instruction (as provided by the CEM)  |
| status_type | [InstructionStatus](#instructionstatus) | yes | Present status of this instruction. |
| timestamp | date-time (string) | yes | Timestamp when status_type has changed the last time. |


### PowerForecast

<table>
  <tr><th>Type</th><td>Object</td></tr>
  <tr><th>Sent by</th><td>RM</td></tr>
  <tr><th>Description</th><td>Message to inform the CEM about the forecast power exchange between the device and the grid</td></tr>
  <tr><th>Preconditions</th><td><ul><li>Session status is "Initialized" or a ControlType is activated</li><li>ResourceManagerDetails was sent to CEM</li><li>The value of "provides_forecast" in the ResourceManagerDetails was "true"</li></ul></td></tr>
  <tr><th>Trigger</th><td>Sent when a new forecast has been created. Can also be sent immediately after the session has been initialized or when the first forecast has been created</td></tr>
  <tr><th>JSON Schema</th><td><a href="https://github.com/flexiblepower/s2-ws-json/blob/main/s2-json-schema/messages/PowerForecast.schema.json">https://github.com/flexiblepower/s2-ws-json/blob/main/s2-json-schema/messages/PowerForecast.schema.json</a></td></tr>
</table>

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| message_type | string | yes | Fixed value "PowerForecast" |
| message_id | [ID](#id) | yes | Identifier for this message |
| start_time | date-time (string) | yes | Start time of time period that is covered by the profile. |
| elements | array of [PowerForecastElement](#powerforecastelement) | yes | Elements of which this forecast consists. Contains at least one element. Elements must be placed in chronological order. |


### PEBC.PowerConstraints

<table>
  <tr><th>Type</th><td>Object</td></tr>
  <tr><th>Sent by</th><td>RM</td></tr>
  <tr><th>Description</th><td>Message describing to the CEM what a PowerEnvelope for this resource can look like</td></tr>
  <tr><th>Preconditions</th><td><ul><li>The ControlType PEBC is activated</li></ul></td></tr>
  <tr><th>Trigger</th><td>There are new PowerConstrainst for the RM. Can be sent immediately after the PEBC ControlType has been activated. It is also possible for the RM to send multiple PowerConstrainst with different "valid_from" values.</td></tr>
  <tr><th>JSON Schema</th><td><a href="https://github.com/flexiblepower/s2-ws-json/blob/main/s2-json-schema/messages/PEBC.PowerConstraints.schema.json">https://github.com/flexiblepower/s2-ws-json/blob/main/s2-json-schema/messages/PEBC.PowerConstraints.schema.json</a></td></tr>
</table>

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| message_type | string | yes | Fixed value "PEBC.PowerConstraints" |
| message_id | [ID](#id) | yes | Identifier for this message |
| id | [ID](#id) | yes | Identifier of this PEBC.PowerConstraints. Must be unique in the scope of the Resource Manager, for at least the duration of the session between Resource Manager and CEM. |
| valid_from | date-time (string) | yes | Moment this PEBC.PowerConstraints start to be valid |
| valid_until | date-time (string) | no | Moment until this PEBC.PowerConstraints is valid. If valid_until is not present, there is no determined end time of this PEBC.PowerConstraints. |
| consequence_type | [PEBC.PowerEnvelopeConsequenceType](#pebcpowerenvelopeconsequencetype) | yes | Type of consequence of limiting power |
| allowed_limit_ranges | array of [PEBC.AllowedLimitRange](#pebcallowedlimitrange) | yes | The actual constraints. There shall be at least one PEBC.AllowedLimitRange for the UPPER_LIMIT and at least one AllowedLimitRange for the LOWER_LIMIT. It is allowed to have multiple PEBC.AllowedLimitRange objects with identical CommodityQuantities and LimitTypes. |


### PEBC.EnergyConstraint

<table>
  <tr><th>Type</th><td>Object</td></tr>
  <tr><th>Sent by</th><td>RM</td></tr>
  <tr><th>Description</th><td>Message describing to the CEM how much energy the resource must consume or produce within a certain time. When used, this is an additional constraint for what a PowerEnvelope for this resource can look like.</td></tr>
  <tr><th>Preconditions</th><td><ul><li>The ControlType PEBC is activated</li><li>There are active PEBC.PowerConstraints for the indicated time (see "valid_from" in both the PEBC.PowerConstraints and PEBC.EnergyConstraints).</li></ul></td></tr>
  <tr><th>Trigger</th><td>There are new EnergyConstrainst for the CEM. Can be sent immediately after the PEBC ControlType has been activated. It is also possible for the RM to send multiple EnergyConstrainst with different "valid_from" values.</td></tr>
  <tr><th>JSON Schema</th><td><a href="https://github.com/flexiblepower/s2-ws-json/blob/main/s2-json-schema/messages/PEBC.EnergyConstraint.schema.json">https://github.com/flexiblepower/s2-ws-json/blob/main/s2-json-schema/messages/PEBC.EnergyConstraint.schema.json</a></td></tr>
</table>

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| message_type | string | yes | Fixed value "PEBC.EnergyConstraint" |
| message_id | [ID](#id) | yes | Identifier for this message |
| id | [ID](#id) | yes | Identifier of this PEBC.EnergyConstraints. Must be unique in the scope of the Resource Manager, for at least the duration of the session between Resource Manager and CEM. |
| valid_from | date-time (string) | yes | Moment this PEBC.EnergyConstraints information starts to be valid |
| valid_until | date-time (string) | yes | Moment until this PEBC.EnergyConstraints information is valid. |
| upper_average_power | number | yes | Upper average power within the time period given by valid_from and valid_until. If the duration is multiplied with this power value, then the associated upper energy content can be derived. This is the highest amount of energy the resource will consume during that period of time. The Power Envelope created by the CEM must allow at least this much energy consumption (in case the number is positive). Must be greater than or equal to lower_average_power, and can be negative in case of energy production. |
| lower_average_power | number | yes | Lower average power within the time period given by valid_from and valid_until. If the duration is multiplied with this power value, then the associated lower energy content can be derived. This is the lowest amount of energy the resource will consume during that period of time. The Power Envelope created by the CEM must allow at least this much energy production (in case the number is negative). Must be greater than or equal to lower_average_power, and can be negative in case of energy production. |
| commodity_quantity | [CommodityQuantity](#commodityquantity) | yes | Type of power quantity which applies to upper_average_power and lower_average_power |


### PEBC.Instruction

<table>
  <tr><th>Type</th><td>Object</td></tr>
  <tr><th>Sent by</th><td>CEM</td></tr>
  <tr><th>Description</th><td>Instruction from the CEM to apply a PowerEnvelope for this resource.</td></tr>
  <tr><th>Preconditions</th><td><ul><li>The ControlType PEBC is activated</li><li>PEBC.PowerConstraints was sent by RM and still active (not revoked)</li></ul></td></tr>
  <tr><th>Trigger</th><td>The CEM has decided to apply a PowerEnvelope based on its internal logic.</td></tr>
  <tr><th>JSON Schema</th><td><a href="https://github.com/flexiblepower/s2-ws-json/blob/main/s2-json-schema/messages/PEBC.Instruction.schema.json">https://github.com/flexiblepower/s2-ws-json/blob/main/s2-json-schema/messages/PEBC.Instruction.schema.json</a></td></tr>
</table>

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| message_type | string | yes | Fixed value "PEBC.Instruction" |
| message_id | [ID](#id) | yes | Identifier for this message |
| id | [ID](#id) | yes | Identifier of this PEBC.Instruction. Must be unique in the scope of the Resource Manager, for at least the duration of the session between Resource Manager and CEM. |
| execution_time | date-time (string) | yes | Indicates the moment the execution of the instruction shall start. When the specified execution time is in the past, execution must start as soon as possible. |
| abnormal_condition | boolean | yes | Indicates if this is an instruction during an abnormal condition. |
| power_constraints_id | [ID](#id) | yes | Identifier of the PEBC.PowerConstraints this PEBC.Instruction was based on. |
| power_envelopes | array of [PEBC.PowerEnvelope](#pebcpowerenvelope) | yes | The PEBC.PowerEnvelope(s) that should be followed by the Resource Manager. There shall be at least one PEBC.PowerEnvelope, but at most one PEBC.PowerEnvelope for each CommodityQuantity. |


## Data structures used in PEBC messages
### ID

<table>
  <tr><th>Type</th><td>string with pattern "[a-zA-Z0-9\\-_:]{2,64}"</td></tr>
  <tr><th>Description</th><td>Unique identifier (<a href="https://en.wikipedia.org/wiki/Universally_unique_identifier">UUID</a>) for certain objects and messages</td></tr>
  <tr><th>JSON Schema</th><td><a href="https://github.com/flexiblepower/s2-ws-json/blob/main/s2-json-schema/schemas/ID.schema.json">https://github.com/flexiblepower/s2-ws-json/blob/main/s2-json-schema/schemas/ID.schema.json</a></td></tr>
</table>

### Duration

<table>
  <tr><th>Type</th><td>integer (>= 0)</td></tr>
  <tr><th>Description</th><td>Duration described in milliseconds</td></tr>
  <tr><th>JSON Schema</th><td><a href="https://github.com/flexiblepower/s2-ws-json/blob/main/s2-json-schema/schemas/Duration.schema.json">https://github.com/flexiblepower/s2-ws-json/blob/main/s2-json-schema/schemas/Duration.schema.json</a></td></tr>
</table>

### Currency

<table>
  <tr><th>Type</th><td>string</td></tr>
  <tr><th>Description</th><td>Financial currency described as a three letter code (in capitals) according to <a href="https://en.wikipedia.org/wiki/ISO_4217">ISO 4217</a></td></tr>
  <tr><th>JSON Schema</th><td><a href="https://github.com/flexiblepower/s2-ws-json/blob/main/s2-json-schema/schemas/Currency.schema.json">https://github.com/flexiblepower/s2-ws-json/blob/main/s2-json-schema/schemas/Currency.schema.json</a></td></tr>
</table>

### SessionRequestType

<table>
  <tr><th>Type</th><td>Enumeration</td></tr>
  <tr><th>Description</th><td>Types of requests an endpoint can make regarding termiantion of the session.</td></tr>
  <tr><th>JSON Schema</th><td><a href="https://github.com/flexiblepower/s2-ws-json/blob/main/s2-json-schema/schemas/SessionRequestType.schema.json">https://github.com/flexiblepower/s2-ws-json/blob/main/s2-json-schema/schemas/SessionRequestType.schema.json</a></td></tr>
</table>

| Value | Description |
| --- | --- |
| RECONNECT | Please reconnect the WebSocket session. Once reconnected, it starts from scratch with a handshake. |
| TERMINATE | Disconnect the session (client can try to reconnecting with exponential backoff) |


### RevokableObjects

<table>
  <tr><th>Type</th><td>Enumeration</td></tr>
  <tr><th>Description</th><td>Enumeration containing all the types of objects/messages that can be revoked.</td></tr>
  <tr><th>JSON Schema</th><td><a href="https://github.com/flexiblepower/s2-ws-json/blob/main/s2-json-schema/schemas/RevokableObjects.schema.json">https://github.com/flexiblepower/s2-ws-json/blob/main/s2-json-schema/schemas/RevokableObjects.schema.json</a></td></tr>
</table>

| Value | Description |
| --- | --- |
| PEBC.PowerConstraints | Object type PEBC.PowerConstraints |
| PEBC.EnergyConstraint | Object type PEBC.EnergyConstraint |
| PEBC.Instruction | Object type PEBC.Instruction |
| PPBC.PowerProfileDefinition | Object type PPBC.PowerProfileDefinition |
| PPBC.ScheduleInstruction | Object type PPBC.ScheduleInstruction |
| PPBC.StartInterruptionInstruction | Object type PPBC.StartInterruptionInstruction |
| PPBC.EndInterruptionInstruction | Object type PPBC.EndInterruptionInstruction |
| OMBC.SystemDescription | Object type OMBC.SystemDescription |
| OMBC.Instruction | Object type OMBC.Instruction |
| FRBC.SystemDescription | Object type FRBC.SystemDescription |
| FRBC.Instruction | Object type FRBC.Instruction |
| DDBC.SystemDescription | Object type DDBC.SystemDescription |
| DDBC.Instruction | Object type DDBC.Instruction |


### EnergyManagementRole

<table>
  <tr><th>Type</th><td>Enumeration</td></tr>
  <tr><th>Description</th><td>Enumeration for the types of endpoints for an S2 session.</td></tr>
  <tr><th>JSON Schema</th><td><a href="https://github.com/flexiblepower/s2-ws-json/blob/main/s2-json-schema/schemas/EnergyManagementRole.schema.json">https://github.com/flexiblepower/s2-ws-json/blob/main/s2-json-schema/schemas/EnergyManagementRole.schema.json</a></td></tr>
</table>

| Value | Description |
| --- | --- |
| CEM | Customer Energy Manager |
| RM | Resource Manager |


### ReceptionStatusValues

<table>
  <tr><th>Type</th><td>Enumeration</td></tr>
  <tr><th>Description</th><td>Enumeration containing all the possible ways a message could have been received by an S2 endpoint.</td></tr>
  <tr><th>JSON Schema</th><td><a href="https://github.com/flexiblepower/s2-ws-json/blob/main/s2-json-schema/schemas/ReceptionStatusValues.schema.json">https://github.com/flexiblepower/s2-ws-json/blob/main/s2-json-schema/schemas/ReceptionStatusValues.schema.json</a></td></tr>
</table>

| Value | Description |
| --- | --- |
| INVALID_DATA | Message not understood (e.g. not valid JSON, no message_id found). Consequence: Message is ignored, proceed if possible |
| INVALID_MESSAGE | Message was not according to schema. Consequence: Message is ignored, proceed if possible |
| INVALID_CONTENT | Message contents is invalid (e.g. contains a non-existing ID). Somewhat equivalent to BAD_REQUEST in HTTP.. Consequence: Message is ignored, proceed if possible. |
| TEMPORARY_ERROR | Receiver encountered an error. Consequence: Try to send to message again |
| PERMANENT_ERROR | Receiver encountered an error which it cannot recover from. Consequence: Disconnect. |
| OK | Message processed normally. Consequence: Proceed normally. |


### PowerValue

<table>
  <tr><th>Type</th><td>Object</td></tr>
  <tr><th>Description</th><td>Describes the amount of power exchanged between the resource and the grid, according to the defined CommodityQuantity. A positive value indicates energy being delivered from the grid to the resource. A negative value indicates energy being delivered from the resourcce to the grid.</td></tr>
</table>

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| commodity_quantity | [CommodityQuantity](#commodityquantity) | yes | The power quantity the value refers to |
| value | number | yes | Power value expressed in the unit associated with the CommodityQuantity |


### PowerForecastValue

<table>
  <tr><th>Type</th><td>Object</td></tr>
  <tr><th>Description</th><td>Described a forecasted amount of energy being exchanged between resource and the grid, according to the defined CommodityQuantity. When a value_lower_limit is provided, a value_upper limit must also be provided and vice versa. When one of the numbered PPR fields is provided, all of them need to be provided.</td></tr>
</table>

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| value_upper_limit | number | no | The upper boundary of the range with 100 % certainty the power value is in it |
| value_upper_95PPR | number | no | The upper boundary of the range with 95 % certainty the power value is in it |
| value_upper_68PPR | number | no | The upper boundary of the range with 68 % certainty the power value is in it |
| value_expected | number | yes | The expected power value. |
| value_lower_68PPR | number | no | The lower boundary of the range with 68 % certainty the power value is in it |
| value_lower_95PPR | number | no | The lower boundary of the range with 95 % certainty the power value is in it |
| value_lower_limit | number | no | The lower boundary of the range with 100 % certainty the power value is in it |
| commodity_quantity | [CommodityQuantity](#commodityquantity) | yes | The power quantity the value refers to |


### NumberRange

<table>
  <tr><th>Type</th><td>Object</td></tr>
  <tr><th>Description</th><td>Generic datatype indicating a range of numbers.</td></tr>
</table>

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| start_of_range | number | yes | Number that defines the start of the range |
| end_of_range | number | yes | Number that defines the end of the range |


### Role

<table>
  <tr><th>Type</th><td>Object</td></tr>
  <tr><th>Description</th><td>Describes the role of a resource with respect to a commodity</td></tr>
</table>

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| role | [RoleType](#roletype) | yes | Role type of the Resource Manager for the given commodity |
| commodity | [Commodity](#commodity) | yes | Commodity the role refers to. |


### PowerForecastElement

<table>
  <tr><th>Type</th><td>Object</td></tr>
  <tr><th>Description</th><td>Part of a PowerForecast. Describes the PowerForecastValue for a certian Duration.</td></tr>
</table>

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| duration | [Duration](#duration) | yes | Duration of the PowerForecastElement |
| power_values | array of [PowerForecastValue](#powerforecastvalue) | yes | The values of power that are expected for the given period of time. There shall be at least one PowerForecastValue, and at most one PowerForecastValue per CommodityQuantity. |


### PEBC.AllowedLimitRange

<table>
  <tr><th>Type</th><td>Object</td></tr>
  <tr><th>Description</th><td>With a PowerEnvelope the CEM is allowed to send an upper power limit and a lower power limit. This object defines which values for the upper power limit or the lower power limit are allowed (see "limit_type"). The unit of these values is defined by the CommodityQuantity.</td></tr>
</table>

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| commodity_quantity | [CommodityQuantity](#commodityquantity) | yes | Type of power quantity this PEBC.AllowedLimitRange applies to |
| limit_type | [PEBC.PowerEnvelopeLimitType](#pebcpowerenvelopelimittype) | yes | Indicates if this ranges applies to the upper limit or the lower limit |
| range_boundary | [NumberRange](#numberrange) | yes | Boundaries of the power range of this PEBC.AllowedLimitRange. The CEM is allowed to choose values within this range for the power envelope for the limit as described in limit_type. The start of the range shall be smaller or equal than the end of the range.  |
| abnormal_condition_only | boolean | yes | Indicates if this PEBC.AllowedLimitRange may only be used during an abnormal condition |


### PEBC.PowerEnvelope

<table>
  <tr><th>Type</th><td>Object</td></tr>
  <tr><th>Description</th><td>Defines a maximim and a minimum power value for certain moments in time. The unit of the values is defined by the CommodityQuantity.</td></tr>
</table>

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| id | [ID](#id) | yes | Identifier of this PEBC.PowerEnvelope. Must be unique in the scope of the Resource Manager, for at least the duration of the session between Resource Manager and CEM. |
| commodity_quantity | [CommodityQuantity](#commodityquantity) | yes | Type of power quantity this PEBC.PowerEnvelope applies to |
| power_envelope_elements | array of [PEBC.PowerEnvelopeElement](#pebcpowerenvelopeelement) | yes | The elements of this PEBC.PowerEnvelope. Shall contain at least one element. Elements must be placed in chronological order. |


### PEBC.PowerEnvelopeElement

<table>
  <tr><th>Type</th><td>Object</td></tr>
  <tr><th>Description</th><td>Part of a PEBC.PowerEnvelope. Defines a upper power limit and a lower power limit for a certain Duration. The unit of the values is defined by the CommodityQuantity of the parent PEBC.PowerEnvelope object.</td></tr>
</table>

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| duration | [Duration](#duration) | yes | The duration of the element |
| upper_limit | number | yes | Upper power limit according to the commodity_quantity of the containing PEBC.PowerEnvelope. The lower_limit must be smaller or equal to the upper_limit. The Resource Manager is requested to keep the power values for the given commodity quantity equal to or below the upper_limit. The upper_limit shall be in accordance with the constraints provided by the Resource Manager through any PEBC.AllowedLimitRange with limit_type UPPER_LIMIT. |
| lower_limit | number | yes | Lower power limit according to the commodity_quantity of the containing PEBC.PowerEnvelope. The lower_limit must be smaller or equal to the upper_limit. The Resource Manager is requested to keep the power values for the given commodity quantity equal to or above the lower_limit. The lower_limit shall be in accordance with the constraints provided by the Resource Manager through any PEBC.AllowedLimitRange with limit_type LOWER_LIMIT. |


### RoleType

<table>
  <tr><th>Type</th><td>Enumeration</td></tr>
  <tr><th>Description</th><td>Describes the three roles a resource can have for a certain Commodity.</td></tr>
  <tr><th>JSON Schema</th><td><a href="https://github.com/flexiblepower/s2-ws-json/blob/main/s2-json-schema/schemas/RoleType.schema.json">https://github.com/flexiblepower/s2-ws-json/blob/main/s2-json-schema/schemas/RoleType.schema.json</a></td></tr>
</table>

| Value | Description |
| --- | --- |
| ENERGY_PRODUCER | Identifier for RoleType Producer |
| ENERGY_CONSUMER | Identifier for RoleType Consumer |
| ENERGY_STORAGE | Identifier for RoleType Storage |


### Commodity

<table>
  <tr><th>Type</th><td>Enumeration</td></tr>
  <tr><th>Description</th><td>Describes the four types of energy a resource can potentially exchange with a grid (i.e. an energy infrastructure).</td></tr>
  <tr><th>JSON Schema</th><td><a href="https://github.com/flexiblepower/s2-ws-json/blob/main/s2-json-schema/schemas/Commodity.schema.json">https://github.com/flexiblepower/s2-ws-json/blob/main/s2-json-schema/schemas/Commodity.schema.json</a></td></tr>
</table>

| Value | Description |
| --- | --- |
| GAS | Identifier for Commodity GAS |
| HEAT | Identifier for Commodity HEAT |
| ELECTRICITY | Identifier for Commodity ELECTRICITY |
| OIL | Identifier for Commodity OIL |


### CommodityQuantity

<table>
  <tr><th>Type</th><td>Enumeration</td></tr>
  <tr><th>Description</th><td>Describes types of energy a resource can exchange with a grid. A CommodityQuantity is the combination of a type of energy and the associated unit used in S2.</td></tr>
  <tr><th>JSON Schema</th><td><a href="https://github.com/flexiblepower/s2-ws-json/blob/main/s2-json-schema/schemas/CommodityQuantity.schema.json">https://github.com/flexiblepower/s2-ws-json/blob/main/s2-json-schema/schemas/CommodityQuantity.schema.json</a></td></tr>
</table>

| Value | Description |
| --- | --- |
| ELECTRIC.POWER.L1 | Electric power described in Watt on phase 1. If a device utilizes only one phase it should always use L1. |
| ELECTRIC.POWER.L2 | Electric power described in Watt on phase 2. Only applicable for 3 phase devices. |
| ELECTRIC.POWER.L3 | Electric power described in Watt on phase 3. Only applicable for 3 phase devices. |
| ELECTRIC.POWER.3_PHASE_SYMMETRIC | Electric power described in Watt on when power is equally shared among the three phases. Only applicable for 3 phase devices. |
| NATURAL_GAS.FLOW_RATE | Gas flow rate described in liters per second |
| HYDROGEN.FLOW_RATE | Gas flow rate described in grams per second |
| HEAT.TEMPERATURE | Heat described in degrees Celsius |
| HEAT.FLOW_RATE | Flow rate of heat carrying gas or liquid in liters per second |
| HEAT.THERMAL_POWER | Thermal power in Watt |
| OIL.FLOW_RATE | Oil flow rate described in liters per hour |


### InstructionStatus

<table>
  <tr><th>Type</th><td>Enumeration</td></tr>
  <tr><th>Description</th><td>The status types an instruction can have at a certain point in time</td></tr>
  <tr><th>JSON Schema</th><td><a href="https://github.com/flexiblepower/s2-ws-json/blob/main/s2-json-schema/schemas/InstructionStatus.schema.json">https://github.com/flexiblepower/s2-ws-json/blob/main/s2-json-schema/schemas/InstructionStatus.schema.json</a></td></tr>
</table>

| Value | Description |
| --- | --- |
| NEW | Instruction was newly created |
| ACCEPTED | Instruction has been accepted |
| REJECTED | Instruction was rejected |
| REVOKED | Instruction was revoked |
| STARTED | Instruction was executed |
| SUCCEEDED | Instruction finished successfully |
| ABORTED | Instruction was aborted. |


### ControlType

<table>
  <tr><th>Type</th><td>Enumeration</td></tr>
  <tr><th>Description</th><td>A enumeration for ControlTypes used in S2. Additionally, there is a value for indicating the resource doesn't support any ControlType at all, as well as a value to indicate that no ControlType is currently active.</td></tr>
  <tr><th>JSON Schema</th><td><a href="https://github.com/flexiblepower/s2-ws-json/blob/main/s2-json-schema/schemas/ControlType.schema.json">https://github.com/flexiblepower/s2-ws-json/blob/main/s2-json-schema/schemas/ControlType.schema.json</a></td></tr>
</table>

| Value | Description |
| --- | --- |
| POWER_ENVELOPE_BASED_CONTROL | Identifier for the Power Envelope Based Control type |
| POWER_PROFILE_BASED_CONTROL | Identifier for the Power Profile Based Control type |
| OPERATION_MODE_BASED_CONTROL | Identifier for the Operation Mode Based Control type |
| FILL_RATE_BASED_CONTROL | Identifier for the Demand Driven Based Control type |
| DEMAND_DRIVEN_BASED_CONTROL | Identifier for the Fill Rate Based Control type |
| NOT_CONTROLABLE | Identifier that is to be used if no control is possible. Resources of this type can still provide measurements and forecast |
| NO_SELECTION | Identifier that is to be used if no control type is or has been selected.  |


### PEBC.PowerEnvelopeLimitType

<table>
  <tr><th>Type</th><td>Enumeration</td></tr>
  <tr><th>Description</th><td>Enumartion definding the two types of power limits.</td></tr>
  <tr><th>JSON Schema</th><td><a href="https://github.com/flexiblepower/s2-ws-json/blob/main/s2-json-schema/schemas/PEBC.PowerEnvelopeLimitType.schema.json">https://github.com/flexiblepower/s2-ws-json/blob/main/s2-json-schema/schemas/PEBC.PowerEnvelopeLimitType.schema.json</a></td></tr>
</table>

| Value | Description |
| --- | --- |
| UPPER_LIMIT | Indicating the upper limit of a PEBC.PowerEnvelope (see Clause 7.6.2) |
| LOWER_LIMIT | Indicating the lower limit of a PEBC.PowerEnvelope (see Clause 7.6.2) |


### PEBC.PowerEnvelopeConsequenceType

<table>
  <tr><th>Type</th><td>Enumeration</td></tr>
  <tr><th>Description</th><td>Enumartion definding the two types of consequences the CEM should expect when limiting the power of a resource using a PowerEnvelope.</td></tr>
  <tr><th>JSON Schema</th><td><a href="https://github.com/flexiblepower/s2-ws-json/blob/main/s2-json-schema/schemas/PEBC.PowerEnvelopeConsequenceType.schema.json">https://github.com/flexiblepower/s2-ws-json/blob/main/s2-json-schema/schemas/PEBC.PowerEnvelopeConsequenceType.schema.json</a></td></tr>
</table>

| Value | Description |
| --- | --- |
| VANISH | Indicating that the limited load or generated will be lost and not reappear in the future (see Clause 7.6.2) |
| DEFER | Indicating that the limited load or generation will be postponed to a later moment (see Clause 7.6.2) |


