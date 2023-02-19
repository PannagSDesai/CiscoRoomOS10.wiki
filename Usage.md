<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.0 Transitional//EN">
<html><head><title>Python: module Cisco_RoomOS_Lib</title>
<meta http-equiv="Content-Type" content="text/html; charset=utf-8">
</head><body bgcolor="#f0f0f8">

<table width="100%" cellspacing=0 cellpadding=2 border=0 summary="heading">
<tr bgcolor="#7799ee">
<td valign=bottom>&nbsp;<br>
<font color="#ffffff" face="helvetica, arial">&nbsp;<br><big><big><strong>Cisco_RoomOS_Lib</strong></big></big></font></td
><td align=right valign=bottom
><font color="#ffffff" face="helvetica, arial"><a href=".">index</a><br><a href="file:c%3A%5Cusers%5Cpanna%5Cdownloads%5Ccisco_roomos_lib.py">c:\users\panna\downloads\cisco_roomos_lib.py</a></font></td></tr></table>
    <p><tt>Created&nbsp;on&nbsp;Sun&nbsp;Jul&nbsp;&nbsp;3&nbsp;18:43:51&nbsp;2022<br>
&nbsp;<br>
@author:&nbsp;PANNAG S DESAI</tt></p>
<p>
<table width="100%" cellspacing=0 cellpadding=2 border=0 summary="section">
<tr bgcolor="#aa55cc">
<td colspan=3 valign=bottom>&nbsp;<br>
<font color="#ffffff" face="helvetica, arial"><big><strong>Modules</strong></big></font></td></tr>
    
<tr><td bgcolor="#aa55cc"><tt>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</tt></td><td>&nbsp;</td>
<td width="100%"><table width="100%" summary="list"><tr><td width="25%" valign=top><a href="jxmlease.html">jxmlease</a><br>
</td><td width="25%" valign=top><a href="requests.html">requests</a><br>
</td><td width="25%" valign=top><a href="time.html">time</a><br>
</td><td width="25%" valign=top><a href="typing.html">typing</a><br>
</td></tr></table></td></tr></table><p>
<table width="100%" cellspacing=0 cellpadding=2 border=0 summary="section">
<tr bgcolor="#ee77aa">
<td colspan=3 valign=bottom>&nbsp;<br>
<font color="#ffffff" face="helvetica, arial"><big><strong>Classes</strong></big></font></td></tr>
    
<tr><td bgcolor="#ee77aa"><tt>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</tt></td><td>&nbsp;</td>
<td width="100%"><dl>
<dt><font face="helvetica, arial"><a href="builtins.html#object">builtins.object</a>
</font></dt><dd>
<dl>
<dt><font face="helvetica, arial"><a href="Cisco_RoomOS_Lib.html#Cisco_RoomOS">Cisco_RoomOS</a>
</font></dt></dl>
</dd>
</dl>
 <p>
<table width="100%" cellspacing=0 cellpadding=2 border=0 summary="section">
<tr bgcolor="#ffc8d8">
<td colspan=3 valign=bottom>&nbsp;<br>
<font color="#000000" face="helvetica, arial"><a name="Cisco_RoomOS">class <strong>Cisco_RoomOS</strong></a>(<a href="builtins.html#object">builtins.object</a>)</font></td></tr>
    
<tr bgcolor="#ffc8d8"><td rowspan=2><tt>&nbsp;&nbsp;&nbsp;</tt></td>
<td colspan=2><tt><a href="#Cisco_RoomOS">Cisco_RoomOS</a>(address:&nbsp;str,&nbsp;username:&nbsp;str,&nbsp;password:&nbsp;str,&nbsp;ssl_verify:&nbsp;str&nbsp;=&nbsp;False)<br>
&nbsp;<br>
This&nbsp;example&nbsp;module&nbsp;shows&nbsp;various&nbsp;types&nbsp;of&nbsp;documentation&nbsp;available&nbsp;for&nbsp;use<br>
with&nbsp;pydoc.&nbsp;&nbsp;To&nbsp;generate&nbsp;HTML&nbsp;documentation&nbsp;for&nbsp;this&nbsp;module&nbsp;issue&nbsp;the<br>
command:<br>
&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;pydoc&nbsp;-w&nbsp;foo<br>&nbsp;</tt></td></tr>
<tr><td>&nbsp;</td>
<td width="100%">Methods defined here:<br>
<dl><dt><a name="Cisco_RoomOS-__init__"><strong>__init__</strong></a>(self, address: str, username: str, password: str, ssl_verify: str = False)</dt><dd><tt>Initialize&nbsp;self.&nbsp;&nbsp;See&nbsp;help(type(self))&nbsp;for&nbsp;accurate&nbsp;signature.</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-command_activate_NoiseRemoval"><strong>command_activate_NoiseRemoval</strong></a>(self, mode: str)</dt><dd><tt>Description:&nbsp;Activate&nbsp;noise&nbsp;removal&nbsp;on&nbsp;the&nbsp;device.<br>
Usage:&nbsp;Supply&nbsp;Activate&nbsp;to&nbsp;activate&nbsp;the&nbsp;Noise&nbsp;removal&nbsp;feature,&nbsp;Deactivate&nbsp;to&nbsp;deactivate&nbsp;the&nbsp;noise&nbsp;removal.&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN,&nbsp;INTEGRATOR,&nbsp;USER&nbsp;<br>
Note&nbsp;that&nbsp;Noise&nbsp;removal&nbsp;mode&nbsp;should&nbsp;be&nbsp;set&nbsp;to&nbsp;enable&nbsp;to&nbsp;use&nbsp;this&nbsp;feature.&nbsp;Use&nbsp;:&nbsp;to&nbsp;activate</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-command_audioDiagnose_MeasureDelay"><strong>command_audioDiagnose_MeasureDelay</strong></a>(self, output_debug=False)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-command_book_meeting"><strong>command_book_meeting</strong></a>(self, BookingId: str, Title: str, Duration: int = 30, StartTime: str = 'Default')</dt><dd><tt>Description:&nbsp;Book&nbsp;the&nbsp;meeting&nbsp;room&nbsp;for&nbsp;the&nbsp;specified&nbsp;period.&nbsp;If&nbsp;you&nbsp;don’t&nbsp;specify&nbsp;the&nbsp;start&nbsp;time&nbsp;and&nbsp;duration,&nbsp;<br>
the&nbsp;room&nbsp;will&nbsp;be&nbsp;booked&nbsp;from&nbsp;now&nbsp;on&nbsp;and&nbsp;for&nbsp;30&nbsp;minutes.&nbsp;Use&nbsp;get_booking_byID&nbsp;function&nbsp;to&nbsp;confirm&nbsp;if&nbsp;the&nbsp;meeting&nbsp;was&nbsp;scheduled.<br>
Usage:&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN,&nbsp;USER.<br>
Arguments:<br>
BookingId:String&nbsp;(1,&nbsp;128)&nbsp;,&nbsp;A&nbsp;unique&nbsp;identifier&nbsp;for&nbsp;the&nbsp;booking&nbsp;request.<br>
Duration:&nbsp;Integer&nbsp;(0..1440),&nbsp;The&nbsp;duration&nbsp;of&nbsp;the&nbsp;meeting,&nbsp;in&nbsp;minutes.&nbsp;Default&nbsp;value:&nbsp;30<br>
StartTime:String&nbsp;(1,&nbsp;128),&nbsp;The&nbsp;start&nbsp;time&nbsp;of&nbsp;the&nbsp;meeting&nbsp;in&nbsp;the&nbsp;following&nbsp;UTC&nbsp;format:&nbsp;YYYY-MM-DDThh:mm:ssZ.&nbsp;Example:&nbsp;2022-07-20T01:29:00Z.<br>
Title:String&nbsp;(1,&nbsp;128),&nbsp;The&nbsp;title&nbsp;or&nbsp;subject&nbsp;field&nbsp;in&nbsp;the&nbsp;calendar&nbsp;booking.&nbsp;It&nbsp;will&nbsp;also&nbsp;be&nbsp;displayed&nbsp;on&nbsp;screen&nbsp;in&nbsp;the&nbsp;today’s&nbsp;bookings&nbsp;list.</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-command_microphoneToggle_mute"><strong>command_microphoneToggle_mute</strong></a>(self)</dt><dd><tt>Description:&nbsp;Toggle&nbsp;the&nbsp;microphone&nbsp;between&nbsp;muted&nbsp;and&nbsp;unmuted.&nbsp;Returns&nbsp;result&nbsp;along&nbsp;with&nbsp;Microphones&nbsp;Mute&nbsp;status.<br>
Usage:Requires&nbsp;user&nbsp;role:&nbsp;ADMIN,&nbsp;INTEGRATOR,&nbsp;USER</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-command_music_mode"><strong>command_music_mode</strong></a>(self)</dt><dd><tt>Description:&nbsp;Start&nbsp;using&nbsp;MusicMode&nbsp;in&nbsp;the&nbsp;current&nbsp;call.&nbsp;Music&nbsp;mode&nbsp;allows&nbsp;the&nbsp;dynamic&nbsp;range&nbsp;of&nbsp;music&nbsp;go&nbsp;<br>
through.&nbsp;When&nbsp;Music&nbsp;mode&nbsp;is&nbsp;in&nbsp;use,&nbsp;sound&nbsp;level&nbsp;variations&nbsp;are&nbsp;transmitted&nbsp;intact&nbsp;and&nbsp;the&nbsp;noise&nbsp;<br>
filtering&nbsp;is&nbsp;kept&nbsp;to&nbsp;a&nbsp;minimum.&nbsp;MusicMode&nbsp;is&nbsp;automatically&nbsp;turned&nbsp;off&nbsp;when&nbsp;the&nbsp;call&nbsp;ends.<br>
Usage:&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN,&nbsp;INTEGRATOR,&nbsp;USER</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-get_audio_status"><strong>get_audio_status</strong></a>(self, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;Get&nbsp;audio&nbsp;status<br>
Usage&nbsp;:&nbsp;call&nbsp;the&nbsp;function&nbsp;which&nbsp;returns&nbsp;data&nbsp;in&nbsp;XML&nbsp;structure</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-get_booking_byID"><strong>get_booking_byID</strong></a>(self, BookingId: str)</dt><dd><tt>Description:&nbsp;Get&nbsp;the&nbsp;booking&nbsp;information&nbsp;for&nbsp;a&nbsp;specific&nbsp;ID.<br>
Usage:&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN,&nbsp;USER.&nbsp;<br>
Arguments:<br>
BookingId:String&nbsp;(1,&nbsp;128)&nbsp;,&nbsp;A&nbsp;unique&nbsp;identifier&nbsp;used&nbsp;for&nbsp;the&nbsp;booking&nbsp;request.</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-get_bookings_list"><strong>get_bookings_list</strong></a>(self, Days: int, DayOffset: int = 0, Limit: int = 15, Offset: int = 0)</dt><dd><tt>Description:&nbsp;Book&nbsp;the&nbsp;meeting&nbsp;room&nbsp;for&nbsp;the&nbsp;specified&nbsp;period.&nbsp;If&nbsp;you&nbsp;don’t&nbsp;specify&nbsp;the&nbsp;start&nbsp;time&nbsp;and&nbsp;duration,&nbsp;<br>
the&nbsp;room&nbsp;will&nbsp;be&nbsp;booked&nbsp;from&nbsp;now&nbsp;on&nbsp;and&nbsp;for&nbsp;30&nbsp;minutes.<br>
Usage:&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN,&nbsp;USER<br>
Arguments:<br>
Days:&nbsp;Integer&nbsp;(1..365),&nbsp;Number&nbsp;of&nbsp;days&nbsp;to&nbsp;retrieve&nbsp;bookings&nbsp;from.<br>
DayOffset:&nbsp;Integer&nbsp;(0..365),&nbsp;Which&nbsp;day&nbsp;to&nbsp;start&nbsp;the&nbsp;search&nbsp;from&nbsp;(today:&nbsp;0,&nbsp;tomorrow:&nbsp;1,&nbsp;…).&nbsp;Default&nbsp;value:&nbsp;0<br>
Limit:&nbsp;Integer&nbsp;(1..65534),&nbsp;Max&nbsp;number&nbsp;of&nbsp;bookings&nbsp;to&nbsp;list.&nbsp;Default&nbsp;value:&nbsp;15<br>
Offset:&nbsp;Integer&nbsp;(0..65534),&nbsp;Offset&nbsp;number&nbsp;of&nbsp;bookings&nbsp;for&nbsp;this&nbsp;search.&nbsp;Default&nbsp;value:&nbsp;0</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-get_call_history"><strong>get_call_history</strong></a>(self, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;Get&nbsp;call&nbsp;history<br>
Usage:&nbsp;Call&nbsp;the&nbsp;function&nbsp;,&nbsp;returns&nbsp;json&nbsp;structured&nbsp;output&nbsp;for&nbsp;all&nbsp;calls</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-get_device_backup"><strong>get_device_backup</strong></a>(self)</dt><dd><tt>Description:&nbsp;Get&nbsp;device&nbsp;configuration&nbsp;backup<br>
Usage:&nbsp;Call&nbsp;the&nbsp;function&nbsp;that&nbsp;returns&nbsp;the&nbsp;data&nbsp;in&nbsp;XML&nbsp;format&nbsp;file&nbsp;located&nbsp;in&nbsp;specified&nbsp;optional&nbsp;path&nbsp;with&nbsp;device&nbsp;name&nbsp;as&nbsp;file&nbsp;name</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-get_device_status"><strong>get_device_status</strong></a>(self, return_type: str = 'json')</dt><dd><tt>Description:&nbsp;Get&nbsp;full&nbsp;device&nbsp;status<br>
Usage:&nbsp;Run&nbsp;the&nbsp;function&nbsp;that&nbsp;returns&nbsp;data&nbsp;by&nbsp;default&nbsp;in&nbsp;json&nbsp;format,&nbsp;but&nbsp;can&nbsp;be&nbsp;requested&nbsp;in&nbsp;XML&nbsp;by&nbsp;specifying&nbsp;"xml"&nbsp;in&nbsp;argument.</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-get_device_video_config"><strong>get_device_video_config</strong></a>(self, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;get&nbsp;device&nbsp;video&nbsp;configuration<br>
Usage:&nbsp;call&nbsp;the&nbsp;function&nbsp;that&nbsp;returns&nbsp;data&nbsp;in&nbsp;XML&nbsp;structure</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_EthernetMACaddress"><strong>get_status_EthernetMACaddress</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_EthernetSpeed"><strong>get_status_EthernetSpeed</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_Ipv4_address"><strong>get_status_Ipv4_address</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_Ipv4_gateway"><strong>get_status_Ipv4_gateway</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_Ipv4_subnetMask"><strong>get_status_Ipv4_subnetMask</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_Ipv6_address"><strong>get_status_Ipv6_address</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_Ipv6_gateway"><strong>get_status_Ipv6_gateway</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_Ipv6_linkLocalAddress"><strong>get_status_Ipv6_linkLocalAddress</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_audio_input_connectors"><strong>get_status_audio_input_connectors</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_audio_input_keyclick_attenuate"><strong>get_status_audio_input_keyclick_attenuate</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_audio_input_microphone_mute"><strong>get_status_audio_input_microphone_mute</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_audio_input_usbc_mute"><strong>get_status_audio_input_usbc_mute</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_audio_mic_music_mode"><strong>get_status_audio_mic_music_mode</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_audio_mic_muted"><strong>get_status_audio_mic_muted</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_audio_output_measured_hdmiarcDelay"><strong>get_status_audio_output_measured_hdmiarcDelay</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_audio_output_measured_hdmicecDelay"><strong>get_status_audio_output_measured_hdmicecDelay</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_audio_volume_mute"><strong>get_status_audio_volume_mute</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_bookings_currentId"><strong>get_status_bookings_currentId</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_callProtocol"><strong>get_status_callProtocol</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_call_answered"><strong>get_status_call_answered</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_call_answered_transferredFrom"><strong>get_status_call_answered_transferredFrom</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_call_callType"><strong>get_status_call_callType</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_call_callbackNumber"><strong>get_status_call_callbackNumber</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_call_deviceType"><strong>get_status_call_deviceType</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_call_direction"><strong>get_status_call_direction</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_call_displayName"><strong>get_status_call_displayName</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_call_duration"><strong>get_status_call_duration</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_call_encryptionType"><strong>get_status_call_encryptionType</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_call_facilityServiceId"><strong>get_status_call_facilityServiceId</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_call_holdReason"><strong>get_status_call_holdReason</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_call_ice"><strong>get_status_call_ice</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_call_placedOnHold"><strong>get_status_call_placedOnHold</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_call_receiveRate"><strong>get_status_call_receiveRate</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_call_remoteNumber"><strong>get_status_call_remoteNumber</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_call_status"><strong>get_status_call_status</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_call_transmitRate"><strong>get_status_call_transmitRate</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_camera_capabilities"><strong>get_status_camera_capabilities</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_camera_connected"><strong>get_status_camera_connected</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_camera_lightingConditions"><strong>get_status_camera_lightingConditions</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_camera_manufacturer"><strong>get_status_camera_manufacturer</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_camera_model"><strong>get_status_camera_model</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_camera_positionPan"><strong>get_status_camera_positionPan</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_camera_positionTilt"><strong>get_status_camera_positionTilt</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_camera_positionZoom"><strong>get_status_camera_positionZoom</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_capabilities_maxActiveCalls"><strong>get_status_capabilities_maxActiveCalls</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_capabilities_maxAudioCalls"><strong>get_status_capabilities_maxAudioCalls</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_capabilities_maxCalls"><strong>get_status_capabilities_maxCalls</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_capabilities_maxVideoCalls"><strong>get_status_capabilities_maxVideoCalls</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_cdpAddress"><strong>get_status_cdpAddress</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_cdpCapabilities"><strong>get_status_cdpCapabilities</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_cdpDeviceId"><strong>get_status_cdpDeviceId</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_cdpDuplex"><strong>get_status_cdpDuplex</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_cdpManagementIP"><strong>get_status_cdpManagementIP</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_cdpPlatform"><strong>get_status_cdpPlatform</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_cdpPortId"><strong>get_status_cdpPortId</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_cdpSysName"><strong>get_status_cdpSysName</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_cdpVTPmanagement"><strong>get_status_cdpVTPmanagement</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_cdpVersion"><strong>get_status_cdpVersion</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_cdpVoIPAppliancevlanId"><strong>get_status_cdpVoIPAppliancevlanId</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_conference_DND"><strong>get_status_conference_DND</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_conference_activeSpeaker_callId"><strong>get_status_conference_activeSpeaker_callId</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_conference_capabilities_hold"><strong>get_status_conference_capabilities_hold</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_conference_sipSessionId"><strong>get_status_conference_sipSessionId</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_conferenece_authRequest"><strong>get_status_conferenece_authRequest</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_conferenece_bookingId"><strong>get_status_conferenece_bookingId</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_connectedHardware_ID"><strong>get_status_connectedHardware_ID</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_connectedHardware_Name"><strong>get_status_connectedHardware_Name</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_connectedHardware_SoftwareInfo"><strong>get_status_connectedHardware_SoftwareInfo</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_connectedHardware_info"><strong>get_status_connectedHardware_info</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_connectedHardware_serial"><strong>get_status_connectedHardware_serial</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_connectedHardware_status"><strong>get_status_connectedHardware_status</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_diagnosticMessage_description"><strong>get_status_diagnosticMessage_description</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_diagnosticMessage_level"><strong>get_status_diagnosticMessage_level</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_diagnosticMessage_type"><strong>get_status_diagnosticMessage_type</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_dnsDomainName"><strong>get_status_dnsDomainName</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_dnsServerAddress"><strong>get_status_dnsServerAddress</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_fecc_inputSource_ID"><strong>get_status_fecc_inputSource_ID</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_fecc_inputSource_Id"><strong>get_status_fecc_inputSource_Id</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_fecc_inputSource_Options"><strong>get_status_fecc_inputSource_Options</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_fecc_inputSource_name"><strong>get_status_fecc_inputSource_name</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_fecc_mode"><strong>get_status_fecc_mode</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_fecc_presetsNumber"><strong>get_status_fecc_presetsNumber</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_h320_gatewayAddress"><strong>get_status_h320_gatewayAddress</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_h320_gatewayId"><strong>get_status_h320_gatewayId</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_h320_gatewayMode"><strong>get_status_h320_gatewayMode</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_h320_gatewayNumber"><strong>get_status_h320_gatewayNumber</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_h320_gatewayReason"><strong>get_status_h320_gatewayReason</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_h320_gatewayStatus"><strong>get_status_h320_gatewayStatus</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_h323_gatekeeperAddress"><strong>get_status_h323_gatekeeperAddress</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_h323_gatekeeperPort"><strong>get_status_h323_gatekeeperPort</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_h323_gatekeeperRegistration"><strong>get_status_h323_gatekeeperRegistration</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_h323_gatekeeperRejection"><strong>get_status_h323_gatekeeperRejection</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_h323_gatewayMode"><strong>get_status_h323_gatewayMode</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_h323_gatewayMode_reason"><strong>get_status_h323_gatewayMode_reason</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_mediaChannel_audioProtocol"><strong>get_status_mediaChannel_audioProtocol</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_mediaChannel_count"><strong>get_status_mediaChannel_count</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_mediaChannel_encryption"><strong>get_status_mediaChannel_encryption</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_netStat_Bytes"><strong>get_status_netStat_Bytes</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_netStat_ChannelRate"><strong>get_status_netStat_ChannelRate</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_netStat_Jitter"><strong>get_status_netStat_Jitter</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_netStat_LastIntervalLost"><strong>get_status_netStat_LastIntervalLost</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_netStat_LastIntervalReceived"><strong>get_status_netStat_LastIntervalReceived</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_netStat_Loss"><strong>get_status_netStat_Loss</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_netStat_MaxJitter"><strong>get_status_netStat_MaxJitter</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_netStat_Packets"><strong>get_status_netStat_Packets</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_netStat_ParticipantId"><strong>get_status_netStat_ParticipantId</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_netStat_Type"><strong>get_status_netStat_Type</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_peoplePresence"><strong>get_status_peoplePresence</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_provisioning_SWcurrent_versionID"><strong>get_status_provisioning_SWcurrent_versionID</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_provisioning_status"><strong>get_status_provisioning_status</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_proximityStatus"><strong>get_status_proximityStatus</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_roomPreset_defined"><strong>get_status_roomPreset_defined</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_roomPreset_description"><strong>get_status_roomPreset_description</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_roomPreset_type"><strong>get_status_roomPreset_type</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_room_airQualityIndex"><strong>get_status_room_airQualityIndex</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_room_ambientTemperature"><strong>get_status_room_ambientTemperature</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_sip_RegistrationStatus"><strong>get_status_sip_RegistrationStatus</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_sip_alternateURI"><strong>get_status_sip_alternateURI</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_sip_authentication"><strong>get_status_sip_authentication</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_sip_callForward_Mode"><strong>get_status_sip_callForward_Mode</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_sip_callForward_URI"><strong>get_status_sip_callForward_URI</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_sip_callForward_displayName"><strong>get_status_sip_callForward_displayName</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_sip_mailbox_messageWaiting"><strong>get_status_sip_mailbox_messageWaiting</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_sip_mailbox_uri"><strong>get_status_sip_mailbox_uri</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_sip_proxyAddress"><strong>get_status_sip_proxyAddress</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_sip_proxyStatus"><strong>get_status_sip_proxyStatus</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_sip_registrationAuthentication"><strong>get_status_sip_registrationAuthentication</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_sip_registrationURI"><strong>get_status_sip_registrationURI</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_sip_security"><strong>get_status_sip_security</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_sip_verified"><strong>get_status_sip_verified</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_speakerTrack_activeConnector"><strong>get_status_speakerTrack_activeConnector</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_speakerTrack_availability"><strong>get_status_speakerTrack_availability</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_speakerTrack_status"><strong>get_status_speakerTrack_status</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_unit_fan_speed"><strong>get_status_unit_fan_speed</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_unit_module_SerialNumber"><strong>get_status_unit_module_SerialNumber</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_unit_module_compatibilityScore"><strong>get_status_unit_module_compatibilityScore</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_unit_notification"><strong>get_status_unit_notification</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_unit_notificationType"><strong>get_status_unit_notificationType</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_unit_productID"><strong>get_status_unit_productID</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_unit_productPlatform"><strong>get_status_unit_productPlatform</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_unit_productType"><strong>get_status_unit_productType</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_unit_software_displayName"><strong>get_status_unit_software_displayName</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_unit_software_installed"><strong>get_status_unit_software_installed</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_unit_software_version"><strong>get_status_unit_software_version</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_unit_temperature_status"><strong>get_status_unit_temperature_status</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_unit_timeNow"><strong>get_status_unit_timeNow</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_unit_uptime"><strong>get_status_unit_uptime</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_unit_wifiAvailability"><strong>get_status_unit_wifiAvailability</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_voice_VLANID"><strong>get_status_voice_VLANID</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_wifi_BSSID"><strong>get_status_wifi_BSSID</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_wifi_InterfaceEnabled"><strong>get_status_wifi_InterfaceEnabled</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_wifi_InterfaceReason"><strong>get_status_wifi_InterfaceReason</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_wifi_MacAddress"><strong>get_status_wifi_MacAddress</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_wifi_Phase2Method"><strong>get_status_wifi_Phase2Method</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_wifi_RSSI"><strong>get_status_wifi_RSSI</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_wifi_RawSSID"><strong>get_status_wifi_RawSSID</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_wifi_Reason"><strong>get_status_wifi_Reason</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_wifi_Region"><strong>get_status_wifi_Region</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_wifi_ScanResult_flag"><strong>get_status_wifi_ScanResult_flag</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_wifi_Status"><strong>get_status_wifi_Status</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_wifi_channel"><strong>get_status_wifi_channel</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_wifi_frequency"><strong>get_status_wifi_frequency</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-get_status_wifi_type"><strong>get_status_wifi_type</strong></a> = inner(self, *n)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-set_allow_remote_access"><strong>set_allow_remote_access</strong></a>(self, address: str, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;Define&nbsp;which&nbsp;IP&nbsp;addresses&nbsp;(IPv4/IPv6)&nbsp;are&nbsp;allowed&nbsp;for&nbsp;remote&nbsp;access&nbsp;to&nbsp;the&nbsp;device&nbsp;from&nbsp;SSH/<br>
HTTP/HTTPS.&nbsp;Multiple&nbsp;IP&nbsp;addresses&nbsp;are&nbsp;separated&nbsp;by&nbsp;a&nbsp;white&nbsp;space.&nbsp;<br>
A&nbsp;network&nbsp;mask&nbsp;(IP&nbsp;range)&nbsp;is&nbsp;specified&nbsp;by&nbsp;&lt;ip&nbsp;address&gt;/N,&nbsp;where&nbsp;N&nbsp;is&nbsp;1-32&nbsp;for&nbsp;IPv4,&nbsp;and&nbsp;N&nbsp;is&nbsp;<br>
1-128&nbsp;for&nbsp;IPv6.&nbsp;The&nbsp;/N&nbsp;is&nbsp;a&nbsp;common&nbsp;indication&nbsp;of&nbsp;a&nbsp;network&nbsp;mask&nbsp;where&nbsp;the&nbsp;first&nbsp;N&nbsp;bits&nbsp;are&nbsp;set.&nbsp;<br>
Usage:&nbsp;String&nbsp;(0..255),&nbsp;A&nbsp;valid&nbsp;IPv4&nbsp;address&nbsp;to&nbsp;be&nbsp;allowed,&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN,&nbsp;USER</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_ambient_noise_estimation_interval"><strong>set_ambient_noise_estimation_interval</strong></a>(self, interval: int = 10, output_debug: bool = False)</dt><dd><tt>Set&nbsp;the&nbsp;interval&nbsp;at&nbsp;which&nbsp;the&nbsp;ambient&nbsp;noise&nbsp;estimation&nbsp;is&nbsp;run,&nbsp;if&nbsp;enabled.&nbsp;The&nbsp;xConfiguration&nbsp;<br>
RoomAnalytics&nbsp;AmbientNoiseEstimation&nbsp;Mode&nbsp;can&nbsp;be&nbsp;used&nbsp;to&nbsp;enable&nbsp;or&nbsp;disable&nbsp;ambient&nbsp;noise&nbsp;<br>
estimations.<br>
Usage:&nbsp;&nbsp;(Default&nbsp;10)-60&nbsp;,Requires&nbsp;user&nbsp;role:&nbsp;ADMIN,&nbsp;INTEGRATOR,&nbsp;USER</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_ambient_noise_estimation_mode"><strong>set_ambient_noise_estimation_mode</strong></a>(self, mode: str, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;The&nbsp;device&nbsp;can&nbsp;estimate&nbsp;the&nbsp;stationary&nbsp;ambient&nbsp;noise&nbsp;level&nbsp;(background&nbsp;noise&nbsp;level)&nbsp;in&nbsp;the&nbsp;<br>
room.&nbsp;The&nbsp;result&nbsp;is&nbsp;reported&nbsp;in&nbsp;the&nbsp;RoomAnalytics&nbsp;AmbientNoise&nbsp;Level&nbsp;dBA&nbsp;status.&nbsp;The&nbsp;status&nbsp;<br>
is&nbsp;updated&nbsp;when&nbsp;a&nbsp;new&nbsp;ambient&nbsp;noise&nbsp;level&nbsp;is&nbsp;detected<br>
Usage&nbsp;:&nbsp;Off/On,&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN,&nbsp;INTEGRATOR,&nbsp;USER</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_audio_noise_removal"><strong>set_audio_noise_removal</strong></a>(self, mode: str, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;Audio&nbsp;Noise&nbsp;Removal<br>
usage&nbsp;mode&nbsp;=&nbsp;on,&nbsp;off</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_auto_answer"><strong>set_auto_answer</strong></a>(self, mode: str, mute: str, delay: int = 0, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;Set&nbsp;Auto&nbsp;Answer&nbsp;on&nbsp;or&nbsp;off&nbsp;along&nbsp;with&nbsp;associated&nbsp;functions&nbsp;like&nbsp;mute&nbsp;and&nbsp;delay&nbsp;in&nbsp;seconds<br>
Usage&nbsp;Provide&nbsp;mode,&nbsp;mute&nbsp;mode&nbsp;and&nbsp;delay&nbsp;is&nbsp;by&nbsp;default&nbsp;0,&nbsp;can&nbsp;be&nbsp;set&nbsp;as&nbsp;desired.</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_bookings_notificationSnooze"><strong>set_bookings_notificationSnooze</strong></a>(self, Id: str, SecondsToSnooze: int = 300)</dt><dd><tt>Description:&nbsp;Sets&nbsp;notifications&nbsp;for&nbsp;the&nbsp;stored&nbsp;bookings&nbsp;in&nbsp;this&nbsp;device&nbsp;to&nbsp;snooze.<br>
Usage:&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN,&nbsp;USER<br>
Arguments:<br>
Id:String&nbsp;(0,&nbsp;128),&nbsp;The&nbsp;ID&nbsp;of&nbsp;the&nbsp;notification&nbsp;snooze&nbsp;setting.<br>
SecondsToSnooze:Integer&nbsp;(1..3600),&nbsp;The&nbsp;duration&nbsp;of&nbsp;the&nbsp;snooze&nbsp;period,&nbsp;in&nbsp;seconds.&nbsp;Default&nbsp;value:&nbsp;300</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_call_protocol_priotity"><strong>set_call_protocol_priotity</strong></a>(self, protocol: str, output_debug: bool = False)</dt><dd><tt>Descriptopn:&nbsp;Set&nbsp;protocol&nbsp;priority&nbsp;for&nbsp;calls<br>
Usage:&nbsp;WebRTC,&nbsp;Auto</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_cdp_mode"><strong>set_cdp_mode</strong></a>(self, mode: str, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;Enable&nbsp;or&nbsp;disable&nbsp;the&nbsp;CDP&nbsp;(Cisco&nbsp;Discovery&nbsp;Protocol)&nbsp;daemon.&nbsp;Enabling&nbsp;CDP&nbsp;will&nbsp;make&nbsp;the&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;device&nbsp;report&nbsp;certain&nbsp;statistics&nbsp;and&nbsp;device&nbsp;identifiers&nbsp;to&nbsp;a&nbsp;CDP-enabled&nbsp;switch.&nbsp;If&nbsp;CDP&nbsp;is&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;disabled,&nbsp;the&nbsp;Network&nbsp;VLAN&nbsp;Voice&nbsp;Mode:&nbsp;Auto&nbsp;setting&nbsp;will&nbsp;not&nbsp;work<br>
Usage:&nbsp;Off/On&nbsp;,&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_date_format"><strong>set_date_format</strong></a>(self, date_format: str, output_debug: bool = False)</dt><dd><tt>Descriotion:&nbsp;Define&nbsp;the&nbsp;date&nbsp;format.<br>
Usage:&nbsp;DD_MM_YY/MM_DD_YY/YY_MM_DD,&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN,&nbsp;USER</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_default_call_protocol"><strong>set_default_call_protocol</strong></a>(self, protocol: str, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;Set&nbsp;the&nbsp;default&nbsp;call&nbsp;protocol<br>
Usage&nbsp;:&nbsp;Auto/H320/H323/Sip/Spark</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_default_call_rate"><strong>set_default_call_rate</strong></a>(self, value: int = 6000, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;Default&nbsp;call&nbsp;rate<br>
usage&nbsp;64-6000</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_encryption_mode"><strong>set_encryption_mode</strong></a>(self, mode: str, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;Encrytion&nbsp;Mode<br>
usage&nbsp;Off/On/BestEffort</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_far_end_ctrl_sig_capbality"><strong>set_far_end_ctrl_sig_capbality</strong></a>(self, mode: str, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;far&nbsp;end&nbsp;control&nbsp;signal&nbsp;capability<br>
usage&nbsp;Off/On</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_h323_alias_id"><strong>set_h323_alias_id</strong></a>(self, alias_id: str, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;Define&nbsp;the&nbsp;H.323&nbsp;Alias&nbsp;ID,&nbsp;which&nbsp;is&nbsp;used&nbsp;to&nbsp;address&nbsp;the&nbsp;device&nbsp;on&nbsp;a&nbsp;H.323&nbsp;Gatekeeper&nbsp;and&nbsp;will&nbsp;<br>
be&nbsp;displayed&nbsp;in&nbsp;the&nbsp;call&nbsp;lists<br>
Usage&nbsp;:&nbsp;Proper&nbsp;alias&nbsp;ID</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_h323_auth_mode"><strong>set_h323_auth_mode</strong></a>(self, mode: str, output_debug: bool = False)</dt><dd><tt>Off:&nbsp;The&nbsp;device&nbsp;will&nbsp;not&nbsp;try&nbsp;to&nbsp;authenticate&nbsp;itself&nbsp;to&nbsp;a&nbsp;H.323&nbsp;Gatekeeper,&nbsp;but&nbsp;will&nbsp;still&nbsp;try&nbsp;a&nbsp;<br>
normal&nbsp;registration.<br>
On:&nbsp;If&nbsp;an&nbsp;H.323&nbsp;Gatekeeper&nbsp;indicates&nbsp;that&nbsp;it&nbsp;requires&nbsp;authentication,&nbsp;the&nbsp;device&nbsp;will&nbsp;try&nbsp;<br>
to&nbsp;authenticate&nbsp;itself&nbsp;to&nbsp;the&nbsp;gatekeeper.&nbsp;Requires&nbsp;the&nbsp;H323&nbsp;Authentication&nbsp;LoginName&nbsp;<br>
and&nbsp;H323&nbsp;Authentication&nbsp;Password&nbsp;settings&nbsp;to&nbsp;be&nbsp;defined&nbsp;on&nbsp;both&nbsp;the&nbsp;device&nbsp;and&nbsp;the&nbsp;<br>
Gatekeeper<br>
usage&nbsp;Off/On</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_h323_encryption_key_size"><strong>set_h323_encryption_key_size</strong></a>(self, size: str = 'Min1024bit', output_debug: bool = False)</dt><dd><tt>Description:&nbsp;Set&nbsp;the&nbsp;encryption&nbsp;key&nbsp;size&nbsp;for&nbsp;H323<br>
usage&nbsp;:&nbsp;Max1024bit/Min1024bit/Min2048bit</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_h323_gateway_address"><strong>set_h323_gateway_address</strong></a>(self, address: str, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;Define&nbsp;the&nbsp;IP&nbsp;address&nbsp;of&nbsp;the&nbsp;Gatekeeper.&nbsp;Requires&nbsp;H323&nbsp;CallSetup&nbsp;Mode&nbsp;to&nbsp;be&nbsp;set&nbsp;to&nbsp;<br>
Gatekeeper.<br>
Usage&nbsp;:&nbsp;Valid&nbsp;IPv4&nbsp;or&nbsp;IPv6&nbsp;addresses&nbsp;or&nbsp;DNS&nbsp;record&nbsp;address</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_h323_login_name_password"><strong>set_h323_login_name_password</strong></a>(self, name: str, password: str, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;The&nbsp;device&nbsp;sends&nbsp;the&nbsp;H323&nbsp;Authentication&nbsp;Login&nbsp;Name&nbsp;and&nbsp;the&nbsp;H323&nbsp;Authentication&nbsp;Password&nbsp;<br>
to&nbsp;an&nbsp;H.323&nbsp;Gatekeeper&nbsp;for&nbsp;authentication.&nbsp;The&nbsp;authentication&nbsp;is&nbsp;a&nbsp;one&nbsp;way&nbsp;authentication&nbsp;from&nbsp;<br>
the&nbsp;device&nbsp;to&nbsp;the&nbsp;H.323&nbsp;Gatekeeper,&nbsp;i.e.&nbsp;the&nbsp;device&nbsp;is&nbsp;authenticated&nbsp;to&nbsp;the&nbsp;gatekeeper.&nbsp;If&nbsp;the&nbsp;<br>
H.323&nbsp;Gatekeeper&nbsp;indicates&nbsp;that&nbsp;no&nbsp;authentication&nbsp;is&nbsp;required,&nbsp;the&nbsp;device&nbsp;will&nbsp;still&nbsp;try&nbsp;to&nbsp;register.&nbsp;<br>
Requires&nbsp;the&nbsp;H.323&nbsp;Authentication&nbsp;Mode&nbsp;to&nbsp;be&nbsp;enabled.<br>
Usage&nbsp;:&nbsp;Provide&nbsp;Name&nbsp;and&nbsp;password&nbsp;,&nbsp;string</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_http_mode"><strong>set_http_mode</strong></a>(self, mode: str, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;Define&nbsp;whether&nbsp;or&nbsp;not&nbsp;to&nbsp;allow&nbsp;access&nbsp;to&nbsp;the&nbsp;device&nbsp;using&nbsp;the&nbsp;HTTP&nbsp;or&nbsp;HTTPS&nbsp;(HTTP&nbsp;Secure)&nbsp;<br>
protocols.&nbsp;Note&nbsp;that&nbsp;the&nbsp;device's&nbsp;web&nbsp;interface&nbsp;use&nbsp;HTTP&nbsp;or&nbsp;HTTPS.&nbsp;If&nbsp;this&nbsp;setting&nbsp;is&nbsp;switched&nbsp;<br>
Off,&nbsp;you&nbsp;cannot&nbsp;use&nbsp;the&nbsp;web&nbsp;interface.<br>
For&nbsp;additional&nbsp;security&nbsp;(encryption&nbsp;and&nbsp;decryption&nbsp;of&nbsp;requests&nbsp;and&nbsp;pages&nbsp;that&nbsp;are&nbsp;returned&nbsp;by&nbsp;<br>
the&nbsp;web&nbsp;server),&nbsp;allow&nbsp;only&nbsp;HTTPS.<br>
Usage:&nbsp;Off/HTTP+HTTPS/HTTPS</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_http_proxy_mode"><strong>set_http_proxy_mode</strong></a>(self, mode: str, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;You&nbsp;can&nbsp;configure&nbsp;to&nbsp;use&nbsp;a&nbsp;proxy&nbsp;server&nbsp;for&nbsp;HTTP,&nbsp;HTTPS,&nbsp;and&nbsp;WebSocket&nbsp;traffic.&nbsp;The&nbsp;HTTP&nbsp;<br>
proxy&nbsp;can&nbsp;be&nbsp;set&nbsp;up&nbsp;manually,&nbsp;it&nbsp;can&nbsp;be&nbsp;auto-configured&nbsp;(PACUrl),&nbsp;fully&nbsp;automated&nbsp;(WPAD),&nbsp;or&nbsp;it&nbsp;<br>
can&nbsp;be&nbsp;turned&nbsp;off.<br>
If&nbsp;NetworkServices&nbsp;HTTP&nbsp;Proxy&nbsp;Mode&nbsp;is&nbsp;not&nbsp;turned&nbsp;Off,&nbsp;you&nbsp;can&nbsp;further&nbsp;specify&nbsp;which&nbsp;<br>
services&nbsp;shall&nbsp;use&nbsp;the&nbsp;proxy&nbsp;in&nbsp;the&nbsp;HttpClient&nbsp;UseHttpProxy,&nbsp;HttpFeedback&nbsp;UseHttpProxy,&nbsp;and&nbsp;<br>
WebEngine&nbsp;UseHttpProxy&nbsp;settings.<br>
Communication&nbsp;with&nbsp;the&nbsp;Cisco&nbsp;Webex&nbsp;cloud&nbsp;will&nbsp;always&nbsp;go&nbsp;via&nbsp;the&nbsp;proxy&nbsp;if&nbsp;NetworkServices&nbsp;<br>
HTTP&nbsp;Proxy&nbsp;Mode&nbsp;is&nbsp;not&nbsp;turned&nbsp;Off.<br>
Regardless&nbsp;of&nbsp;the&nbsp;Proxy&nbsp;Mode,&nbsp;the&nbsp;device&nbsp;will&nbsp;never&nbsp;communicate&nbsp;with&nbsp;CUCM,&nbsp;MRA&nbsp;(CUCM&nbsp;via&nbsp;<br>
Expressway),&nbsp;or&nbsp;TMS&nbsp;via&nbsp;proxy.<br>
Usage&nbsp;:&nbsp;Manual/Off/PACUrl/WPAD</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_http_proxy_pacurl"><strong>set_http_proxy_pacurl</strong></a>(self, url: str, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;Set&nbsp;the&nbsp;URL&nbsp;of&nbsp;the&nbsp;PAC&nbsp;(Proxy&nbsp;Auto&nbsp;Configuration)&nbsp;script.&nbsp;Requires&nbsp;that&nbsp;the&nbsp;NetworkServices&nbsp;<br>
HTTP&nbsp;Proxy&nbsp;Mode&nbsp;is&nbsp;set&nbsp;to&nbsp;PACUrl<br>
Usage:&nbsp;supply&nbsp;URL&nbsp;,Requires&nbsp;user&nbsp;role:&nbsp;ADMIN,&nbsp;USER</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_http_proxy_url"><strong>set_http_proxy_url</strong></a>(self, url: str, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN,&nbsp;USER<br>
Set&nbsp;the&nbsp;URL&nbsp;of&nbsp;the&nbsp;HTTP&nbsp;proxy&nbsp;server.&nbsp;Requires&nbsp;that&nbsp;the&nbsp;NetworkServices&nbsp;HTTP&nbsp;Proxy&nbsp;Mode&nbsp;is&nbsp;<br>
set&nbsp;to&nbsp;Manual.<br>
Usage:&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN,&nbsp;USER<br>
Set&nbsp;the&nbsp;URL&nbsp;of&nbsp;the&nbsp;HTTP&nbsp;proxy&nbsp;server.&nbsp;Requires&nbsp;that&nbsp;the&nbsp;NetworkServices&nbsp;HTTP&nbsp;Proxy&nbsp;Mode&nbsp;is&nbsp;<br>
set&nbsp;to&nbsp;Manual.</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_https_min_tls"><strong>set_https_min_tls</strong></a>(self, tlsv: str, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;Set&nbsp;the&nbsp;lowest&nbsp;version&nbsp;of&nbsp;the&nbsp;TLS&nbsp;(Transport&nbsp;Layer&nbsp;Security)&nbsp;protocol&nbsp;that&nbsp;is&nbsp;allowed&nbsp;for&nbsp;HTTPS.<br>
Usage:&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN&nbsp;,&nbsp;TLSv1.1/TLSv1.2</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_https_strict_transport"><strong>set_https_strict_transport</strong></a>(self, mode: str, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;The&nbsp;HTTP&nbsp;Strict&nbsp;Transport&nbsp;Security&nbsp;header&nbsp;lets&nbsp;a&nbsp;web&nbsp;site&nbsp;inform&nbsp;the&nbsp;browser&nbsp;that&nbsp;it&nbsp;should&nbsp;<br>
never&nbsp;load&nbsp;the&nbsp;site&nbsp;using&nbsp;HTTP&nbsp;and&nbsp;should&nbsp;automatically&nbsp;convert&nbsp;all&nbsp;attempts&nbsp;to&nbsp;access&nbsp;the&nbsp;site&nbsp;<br>
using&nbsp;HTTP&nbsp;to&nbsp;HTTPS&nbsp;requests&nbsp;instead<br>
Usage:&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN,&nbsp;Off/On</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_incoming_call_notification"><strong>set_incoming_call_notification</strong></a>(self, mode: str, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;You&nbsp;can&nbsp;enable&nbsp;an&nbsp;incoming&nbsp;call&nbsp;notification&nbsp;with&nbsp;amplified&nbsp;visuals.&nbsp;The&nbsp;screen&nbsp;and&nbsp;touch&nbsp;<br>
controller&nbsp;will&nbsp;flash&nbsp;red/white&nbsp;approximately&nbsp;once&nbsp;every&nbsp;second&nbsp;(1.75&nbsp;Hz)&nbsp;to&nbsp;make&nbsp;it&nbsp;easier&nbsp;for&nbsp;<br>
hearing&nbsp;impaired&nbsp;users&nbsp;to&nbsp;notice&nbsp;an&nbsp;incoming&nbsp;call.&nbsp;If&nbsp;the&nbsp;device&nbsp;is&nbsp;already&nbsp;in&nbsp;a&nbsp;call&nbsp;the&nbsp;screen&nbsp;<br>
will&nbsp;not&nbsp;flash&nbsp;as&nbsp;this&nbsp;will&nbsp;disturb&nbsp;the&nbsp;on-going&nbsp;call,&nbsp;instead&nbsp;you&nbsp;will&nbsp;get&nbsp;a&nbsp;normal&nbsp;notification&nbsp;on&nbsp;<br>
screen&nbsp;and&nbsp;touch&nbsp;panel.<br>
Usage:&nbsp;AmplifiedVisuals/Default&nbsp;,&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN,&nbsp;INTEGRATOR,&nbsp;USER</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_ipv4_address"><strong>set_ipv4_address</strong></a>(self, address: str, gateway: str, subnetmask: str, output_debug: bool = False)</dt><dd><tt>Requires&nbsp;user&nbsp;role:&nbsp;ADMIN,&nbsp;USER<br>
Define&nbsp;the&nbsp;static&nbsp;IPv4&nbsp;network&nbsp;address&nbsp;for&nbsp;the&nbsp;device.&nbsp;<br>
Define&nbsp;the&nbsp;IPv4&nbsp;network&nbsp;subnet&nbsp;mask.<br>
Define&nbsp;the&nbsp;IPv4&nbsp;network&nbsp;gateway&nbsp;address.&nbsp;<br>
****Applicable&nbsp;only&nbsp;when&nbsp;the&nbsp;Network&nbsp;IPv4&nbsp;Assignment&nbsp;<br>
is&nbsp;set&nbsp;to&nbsp;Static<br>
Usage:&nbsp;String&nbsp;(0,&nbsp;64)&nbsp;a&nbsp;valid&nbsp;IPv4&nbsp;address&nbsp;for&nbsp;IpV4&nbsp;address&nbsp;and&nbsp;Gateway,&nbsp;and&nbsp;valid&nbsp;subnet&nbsp;mask&nbsp;for&nbsp;Subnet&nbsp;mask&nbsp;,&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN,&nbsp;USER</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_ipv4_mode"><strong>set_ipv4_mode</strong></a>(self, mode: str, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;Define&nbsp;how&nbsp;the&nbsp;device&nbsp;will&nbsp;obtain&nbsp;its&nbsp;IPv4&nbsp;address,&nbsp;subnet&nbsp;mask&nbsp;and&nbsp;gateway&nbsp;address.<br>
The&nbsp;client&nbsp;identifier,&nbsp;which&nbsp;is&nbsp;used&nbsp;in&nbsp;the&nbsp;DHCP&nbsp;requests,&nbsp;is&nbsp;different&nbsp;for&nbsp;different&nbsp;products:&nbsp;MAC&nbsp;<br>
address&nbsp;(Touch&nbsp;10),&nbsp;"01"&nbsp;followed&nbsp;by&nbsp;the&nbsp;MAC&nbsp;address&nbsp;(Room&nbsp;Kit,&nbsp;Room&nbsp;Kit&nbsp;Mini,&nbsp;Room&nbsp;55,&nbsp;<br>
Room&nbsp;70,&nbsp;Room&nbsp;70&nbsp;G2,&nbsp;Room&nbsp;70&nbsp;Panorama,&nbsp;Room&nbsp;Panorama,&nbsp;Boards,&nbsp;Codec&nbsp;Plus,&nbsp;and&nbsp;Codec&nbsp;<br>
Pro),&nbsp;and&nbsp;DHCP&nbsp;Unique&nbsp;Identifier&nbsp;(DUID)&nbsp;as&nbsp;specified&nbsp;in&nbsp;<a href="http://www.rfc-editor.org/rfc/rfc4361.txt">RFC&nbsp;4361</a>&nbsp;(other&nbsp;products,&nbsp;including&nbsp;<br>
Room&nbsp;Navigator)<br>
Usage:&nbsp;Static/DHCP&nbsp;,&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN,&nbsp;USER</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_ipv6_address"><strong>set_ipv6_address</strong></a>(self, address: str, gateway: str, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;Define&nbsp;the&nbsp;static&nbsp;IPv6&nbsp;network&nbsp;address&nbsp;for&nbsp;the&nbsp;device&nbsp;and&nbsp;its&nbsp;gateway.<br>
****Applicable&nbsp;only&nbsp;when&nbsp;the&nbsp;Network&nbsp;IPv6&nbsp;<br>
Assignment&nbsp;is&nbsp;set&nbsp;to&nbsp;Static.<br>
Usage:String&nbsp;(0,&nbsp;64)&nbsp;,&nbsp;A&nbsp;valid&nbsp;IPv6&nbsp;address&nbsp;including&nbsp;a&nbsp;network&nbsp;mask.&nbsp;Example:&nbsp;2001:DB8::/48&nbsp;,&nbsp;<br>
Define&nbsp;the&nbsp;IPv6&nbsp;network&nbsp;gateway&nbsp;address.&nbsp;&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN,&nbsp;USER</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_ipv6_dhcp_options"><strong>set_ipv6_dhcp_options</strong></a>(self, mode: str = 'On', output_debug: bool = False)</dt><dd><tt>Description:&nbsp;Retrieve&nbsp;a&nbsp;set&nbsp;of&nbsp;DHCP&nbsp;options,&nbsp;for&nbsp;example&nbsp;NTP&nbsp;and&nbsp;DNS&nbsp;server&nbsp;addresses,&nbsp;from&nbsp;a&nbsp;DHCPv6&nbsp;<br>
server<br>
Usage:&nbsp;Off/On,&nbsp;&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN,&nbsp;USER<br>
Off:&nbsp;Disable&nbsp;the&nbsp;retrieval&nbsp;of&nbsp;DHCP&nbsp;options&nbsp;from&nbsp;a&nbsp;DHCPv6&nbsp;server.<br>
On:&nbsp;Enable&nbsp;the&nbsp;retrieval&nbsp;of&nbsp;a&nbsp;selected&nbsp;set&nbsp;of&nbsp;DHCP&nbsp;options&nbsp;from&nbsp;a&nbsp;DHCPv6&nbsp;server.</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_ipv6_interface_identifier"><strong>set_ipv6_interface_identifier</strong></a>(self, interface_id: str, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;Define&nbsp;the&nbsp;IPv6&nbsp;interface&nbsp;identifier&nbsp;for&nbsp;the&nbsp;device.&nbsp;The&nbsp;interface&nbsp;identifier&nbsp;you&nbsp;choose,&nbsp;either&nbsp;<br>
MAC&nbsp;or&nbsp;Opaque,&nbsp;will&nbsp;determine&nbsp;the&nbsp;method&nbsp;that&nbsp;is&nbsp;used&nbsp;for&nbsp;generating&nbsp;part&nbsp;of&nbsp;the&nbsp;the&nbsp;<br>
IPv6&nbsp;address.&nbsp;This&nbsp;is&nbsp;applicable&nbsp;to&nbsp;both&nbsp;link-local&nbsp;IPv6&nbsp;addresses&nbsp;and&nbsp;Stateless&nbsp;Address&nbsp;<br>
Autoconfiguration&nbsp;(SLAAC)&nbsp;addresses.&nbsp;<br>
The&nbsp;address&nbsp;contains&nbsp;a&nbsp;64-bit&nbsp;prefix&nbsp;and&nbsp;a&nbsp;64-bit&nbsp;interface&nbsp;itentifier&nbsp;generated&nbsp;by&nbsp;the&nbsp;device.&nbsp;<br>
With&nbsp;MAC,&nbsp;an&nbsp;EUI-64&nbsp;based&nbsp;interface&nbsp;identifier&nbsp;is&nbsp;generated,&nbsp;as&nbsp;described&nbsp;in&nbsp;<a href="http://www.rfc-editor.org/rfc/rfc2373.txt">RFC-2373</a>.<br>
With&nbsp;Opaque,&nbsp;a&nbsp;random&nbsp;64-bit&nbsp;interface&nbsp;identifier&nbsp;is&nbsp;generated&nbsp;as&nbsp;described&nbsp;in&nbsp;<a href="http://www.rfc-editor.org/rfc/rfc7217.txt">RFC-7217</a>&nbsp;on&nbsp;<br>
the&nbsp;first&nbsp;boot&nbsp;of&nbsp;the&nbsp;device,&nbsp;and&nbsp;this&nbsp;is&nbsp;used&nbsp;forever,&nbsp;or&nbsp;until&nbsp;factory&nbsp;reset.<br>
Usage:&nbsp;MAC/Opaque&nbsp;,&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN,&nbsp;USER</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_ipv6_mode"><strong>set_ipv6_mode</strong></a>(self, mode: str = 'Autoconf', output_debug: bool = False)</dt><dd><tt>Description:&nbsp;Define&nbsp;how&nbsp;the&nbsp;device&nbsp;will&nbsp;obtain&nbsp;its&nbsp;IPv6&nbsp;address,&nbsp;subnet&nbsp;mask&nbsp;and&nbsp;gateway&nbsp;address.<br>
The&nbsp;client&nbsp;identifier,&nbsp;which&nbsp;is&nbsp;used&nbsp;in&nbsp;the&nbsp;DHCP&nbsp;requests,&nbsp;is&nbsp;different&nbsp;for&nbsp;different&nbsp;products:&nbsp;MAC&nbsp;<br>
address&nbsp;(Touch&nbsp;10),&nbsp;"01"&nbsp;followed&nbsp;by&nbsp;the&nbsp;MAC&nbsp;address&nbsp;(Room&nbsp;Kit,&nbsp;Room&nbsp;Kit&nbsp;Mini,&nbsp;Room&nbsp;55,&nbsp;<br>
Room&nbsp;70,&nbsp;Room&nbsp;70&nbsp;G2,&nbsp;Room&nbsp;70&nbsp;Panorama,&nbsp;Room&nbsp;Panorama,&nbsp;Boards,&nbsp;Codec&nbsp;Plus,&nbsp;and&nbsp;Codec&nbsp;<br>
Pro),&nbsp;and&nbsp;DHCP&nbsp;Unique&nbsp;Identifier&nbsp;(DUID)&nbsp;as&nbsp;specified&nbsp;in&nbsp;<a href="http://www.rfc-editor.org/rfc/rfc4361.txt">RFC&nbsp;4361</a>&nbsp;(other&nbsp;products,&nbsp;including&nbsp;<br>
Room&nbsp;Navigator)<br>
Usage:&nbsp;Static/DHCPv6/Autoconf&nbsp;,&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN,&nbsp;USER</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_ldap_address"><strong>set_ldap_address</strong></a>(self, address: str, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;Set&nbsp;the&nbsp;IP&nbsp;address&nbsp;or&nbsp;hostname&nbsp;of&nbsp;the&nbsp;LDAP&nbsp;server.<br>
Usage:&nbsp;String&nbsp;(0..255),&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_ldap_admin_group"><strong>set_ldap_admin_group</strong></a>(self, group: str, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;Members&nbsp;of&nbsp;this&nbsp;AD&nbsp;(Active&nbsp;Directory)&nbsp;group&nbsp;will&nbsp;be&nbsp;given&nbsp;administrator&nbsp;access.&nbsp;This&nbsp;setting&nbsp;is&nbsp;a&nbsp;<br>
shorthand&nbsp;for&nbsp;saying&nbsp;(memberOf:1.2.840.113556.1.4.1941:=&lt;group&nbsp;name&gt;).&nbsp;<br>
You&nbsp;always&nbsp;have&nbsp;to&nbsp;set&nbsp;either&nbsp;an&nbsp;LDAP&nbsp;Admin&nbsp;Group&nbsp;or&nbsp;an&nbsp;LDAP&nbsp;Admin&nbsp;Filter.&nbsp;An&nbsp;LDAP&nbsp;<br>
Admin&nbsp;Filter&nbsp;takes&nbsp;precedence,&nbsp;so&nbsp;if&nbsp;the&nbsp;UserManagement&nbsp;LDAP&nbsp;Admin&nbsp;Filter&nbsp;is&nbsp;set,&nbsp;the&nbsp;<br>
UserManagement&nbsp;LDAP&nbsp;Admin&nbsp;Group&nbsp;setting&nbsp;is&nbsp;ignored<br>
Usage:&nbsp;String&nbsp;(0..255)&nbsp;,&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_ldap_attribute"><strong>set_ldap_attribute</strong></a>(self, attribute: str, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;The&nbsp;attribute&nbsp;used&nbsp;to&nbsp;map&nbsp;to&nbsp;the&nbsp;provided&nbsp;username.&nbsp;If&nbsp;not&nbsp;set,&nbsp;sAMAccountName&nbsp;is&nbsp;used<br>
Usage:&nbsp;String&nbsp;(0..255)&nbsp;,&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_ldap_basedn"><strong>set_ldap_basedn</strong></a>(self, basedn: str, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;The&nbsp;distinguishing&nbsp;name&nbsp;of&nbsp;the&nbsp;entry&nbsp;at&nbsp;which&nbsp;to&nbsp;start&nbsp;a&nbsp;search&nbsp;(base).<br>
Usage:&nbsp;String&nbsp;(0..255)&nbsp;,&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_ldap_encryption"><strong>set_ldap_encryption</strong></a>(self, encryption: str = 'LDAPS', output_debug: bool = False)</dt><dd><tt>Description:&nbsp;Define&nbsp;how&nbsp;to&nbsp;secure&nbsp;the&nbsp;communication&nbsp;between&nbsp;the&nbsp;device&nbsp;and&nbsp;the&nbsp;LDAP&nbsp;server.&nbsp;You&nbsp;can&nbsp;<br>
override&nbsp;the&nbsp;port&nbsp;number&nbsp;by&nbsp;using&nbsp;the&nbsp;UserManagement&nbsp;LDAP&nbsp;Server&nbsp;Port&nbsp;setting<br>
Usage:&nbsp;LDAPS/None/STARTTLS&nbsp;,&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_ldap_min_tls_version"><strong>set_ldap_min_tls_version</strong></a>(self, tls_version: str = 'TLSv1.2', output_debug: bool = False)</dt><dd><tt>Description:&nbsp;Set&nbsp;the&nbsp;lowest&nbsp;version&nbsp;of&nbsp;the&nbsp;TLS&nbsp;(Transport&nbsp;Layer&nbsp;Security)&nbsp;protocol&nbsp;that&nbsp;is&nbsp;allowed&nbsp;for&nbsp;LDAP<br>
Usage:&nbsp;TLSv1.0/TLSv1.1/TLSv1.2&nbsp;,&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_ldap_mode"><strong>set_ldap_mode</strong></a>(self, mode: str, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;The&nbsp;device&nbsp;supports&nbsp;the&nbsp;use&nbsp;of&nbsp;an&nbsp;LDAP&nbsp;(Lightweight&nbsp;Directory&nbsp;Access&nbsp;Protocol)&nbsp;server&nbsp;as&nbsp;a&nbsp;<br>
central&nbsp;place&nbsp;to&nbsp;store&nbsp;and&nbsp;validate&nbsp;usernames&nbsp;and&nbsp;passwords.&nbsp;Use&nbsp;this&nbsp;setting&nbsp;to&nbsp;configure&nbsp;<br>
whether&nbsp;or&nbsp;not&nbsp;to&nbsp;use&nbsp;LDAP&nbsp;authentication.&nbsp;Our&nbsp;implementation&nbsp;is&nbsp;tested&nbsp;for&nbsp;the&nbsp;Microsoft&nbsp;<br>
Active&nbsp;Directory&nbsp;(AD)&nbsp;service.<br>
If&nbsp;you&nbsp;switch&nbsp;on&nbsp;LDAP&nbsp;Mode,&nbsp;make&nbsp;sure&nbsp;to&nbsp;configure&nbsp;the&nbsp;other&nbsp;UserManagement&nbsp;LDAP&nbsp;settings&nbsp;<br>
to&nbsp;suit&nbsp;your&nbsp;setup<br>
Usage:&nbsp;Off/On&nbsp;,&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_ldap_port"><strong>set_ldap_port</strong></a>(self, port: int = 0, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;Set&nbsp;the&nbsp;port&nbsp;to&nbsp;connect&nbsp;to&nbsp;the&nbsp;LDAP&nbsp;server&nbsp;on.&nbsp;If&nbsp;set&nbsp;to&nbsp;0,&nbsp;use&nbsp;the&nbsp;default&nbsp;for&nbsp;the&nbsp;selected&nbsp;<br>
protocol&nbsp;(see&nbsp;the&nbsp;UserManagement&nbsp;LDAP&nbsp;Encryption&nbsp;setting).<br>
Usage:&nbsp;Integer&nbsp;(0..65535)&nbsp;,&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_ldap_verify_certificate_mode"><strong>set_ldap_verify_certificate_mode</strong></a>(self, mode: str = 'On', output_debug: bool = False)</dt><dd><tt>Description:&nbsp;When&nbsp;the&nbsp;device&nbsp;connects&nbsp;to&nbsp;an&nbsp;LDAP&nbsp;server,&nbsp;the&nbsp;server&nbsp;will&nbsp;identify&nbsp;itself&nbsp;to&nbsp;the&nbsp;device&nbsp;by&nbsp;<br>
presenting&nbsp;its&nbsp;certificate.&nbsp;Use&nbsp;this&nbsp;setting&nbsp;to&nbsp;determine&nbsp;whether&nbsp;or&nbsp;not&nbsp;the&nbsp;device&nbsp;will&nbsp;verify&nbsp;the&nbsp;<br>
server&nbsp;certificate<br>
Usage:&nbsp;Off/On,&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_network_mtu_size"><strong>set_network_mtu_size</strong></a>(self, mtu_size: int = 1500, output_debug: bool = False)</dt><dd><tt>Description:Define&nbsp;the&nbsp;Ethernet&nbsp;MTU&nbsp;(Maximum&nbsp;Transmission&nbsp;Unit)&nbsp;size.&nbsp;The&nbsp;MTU&nbsp;size&nbsp;must&nbsp;be&nbsp;supported&nbsp;<br>
by&nbsp;your&nbsp;network&nbsp;infrastructure.&nbsp;The&nbsp;minimum&nbsp;size&nbsp;is&nbsp;576&nbsp;for&nbsp;IPv4&nbsp;and&nbsp;1280&nbsp;for&nbsp;IPv6<br>
Usage:&nbsp;Integer&nbsp;(576..1500)&nbsp;,&nbsp;default:&nbsp;1500&nbsp;,&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN,&nbsp;USER</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_network_qos_diffserv_audio"><strong>set_network_qos_diffserv_audio</strong></a>(self, audio_priority: int = 46, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;This&nbsp;setting&nbsp;takes&nbsp;effect&nbsp;only&nbsp;if&nbsp;Network&nbsp;QoS&nbsp;Mode&nbsp;is&nbsp;set&nbsp;to&nbsp;Diffserv.<br>
Define&nbsp;which&nbsp;priority&nbsp;Audio&nbsp;packets&nbsp;should&nbsp;have&nbsp;in&nbsp;the&nbsp;IP&nbsp;network.&nbsp;The&nbsp;traffic&nbsp;classes&nbsp;recommended&nbsp;in&nbsp;the&nbsp;DiffServ&nbsp;RFCs&nbsp;map&nbsp;to&nbsp;a&nbsp;decimal&nbsp;value&nbsp;between&nbsp;0&nbsp;and&nbsp;63.&nbsp;Cisco&nbsp;recommends&nbsp;you&nbsp;<br>
use&nbsp;EF&nbsp;for&nbsp;Audio.&nbsp;EF&nbsp;equals&nbsp;the&nbsp;decimal&nbsp;value&nbsp;46.<br>
The&nbsp;priority&nbsp;set&nbsp;here&nbsp;might&nbsp;be&nbsp;overridden&nbsp;when&nbsp;packets&nbsp;are&nbsp;leaving&nbsp;the&nbsp;network&nbsp;controlled&nbsp;by&nbsp;<br>
the&nbsp;local&nbsp;network&nbsp;administrator<br>
Usage:&nbsp;Integer&nbsp;(0..63)&nbsp;,&nbsp;set&nbsp;Audio&nbsp;packet&nbsp;priority,&nbsp;0&nbsp;means&nbsp;'best-effort',&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN,&nbsp;USER</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_network_qos_diffserv_data"><strong>set_network_qos_diffserv_data</strong></a>(self, data_priority: int = 34, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;This&nbsp;setting&nbsp;takes&nbsp;effect&nbsp;only&nbsp;if&nbsp;Network&nbsp;QoS&nbsp;Mode&nbsp;is&nbsp;set&nbsp;to&nbsp;Diffserv.<br>
Define&nbsp;which&nbsp;priority&nbsp;Data&nbsp;packets&nbsp;should&nbsp;have&nbsp;in&nbsp;the&nbsp;IP&nbsp;network.&nbsp;The&nbsp;traffic&nbsp;classes&nbsp;recommended&nbsp;in&nbsp;the&nbsp;DiffServ&nbsp;RFCs&nbsp;map&nbsp;to&nbsp;a&nbsp;decimal&nbsp;value&nbsp;between&nbsp;0&nbsp;and&nbsp;63.&nbsp;Cisco&nbsp;recommends&nbsp;you&nbsp;<br>
use&nbsp;AF41&nbsp;for&nbsp;Data.&nbsp;AF41&nbsp;equals&nbsp;the&nbsp;decimal&nbsp;value&nbsp;34.<br>
The&nbsp;priority&nbsp;set&nbsp;here&nbsp;might&nbsp;be&nbsp;overridden&nbsp;when&nbsp;packets&nbsp;are&nbsp;leaving&nbsp;the&nbsp;network&nbsp;controlled&nbsp;by&nbsp;<br>
the&nbsp;local&nbsp;network&nbsp;administrator<br>
Usage:&nbsp;Integer&nbsp;(0..63)&nbsp;,&nbsp;set&nbsp;Data&nbsp;packet&nbsp;priority,&nbsp;0&nbsp;means&nbsp;'best-effort',&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN,&nbsp;USER</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_network_qos_diffserv_ntp"><strong>set_network_qos_diffserv_ntp</strong></a>(self, ntp_priority: int = 0, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;This&nbsp;setting&nbsp;takes&nbsp;effect&nbsp;only&nbsp;if&nbsp;Network&nbsp;QoS&nbsp;Mode&nbsp;is&nbsp;set&nbsp;to&nbsp;Diffserv.<br>
Define&nbsp;which&nbsp;priority&nbsp;NTP&nbsp;packets&nbsp;should&nbsp;have&nbsp;in&nbsp;the&nbsp;IP&nbsp;network.&nbsp;The&nbsp;traffic&nbsp;classes&nbsp;recomended&nbsp;in&nbsp;the&nbsp;DiffServ&nbsp;RFCs&nbsp;map&nbsp;to&nbsp;a&nbsp;decimal&nbsp;value&nbsp;between&nbsp;0&nbsp;and&nbsp;63.&nbsp;We&nbsp;recommend&nbsp;you&nbsp;<br>
use&nbsp;0&nbsp;for&nbsp;NTP.<br>
The&nbsp;priority&nbsp;set&nbsp;here&nbsp;might&nbsp;be&nbsp;overridden&nbsp;when&nbsp;packets&nbsp;are&nbsp;leaving&nbsp;the&nbsp;network&nbsp;controlled&nbsp;by&nbsp;<br>
the&nbsp;local&nbsp;network&nbsp;administrator<br>
Usage:&nbsp;&nbsp;Integer&nbsp;(0..63)&nbsp;a&nbsp;set&nbsp;priority,&nbsp;0&nbsp;means&nbsp;'best-effort',&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN,&nbsp;USER</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_network_qos_diffserv_signalling"><strong>set_network_qos_diffserv_signalling</strong></a>(self, signalling_priority: int = 24, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;This&nbsp;setting&nbsp;takes&nbsp;effect&nbsp;only&nbsp;if&nbsp;Network&nbsp;QoS&nbsp;Mode&nbsp;is&nbsp;set&nbsp;to&nbsp;Diffserv.<br>
Define&nbsp;which&nbsp;priority&nbsp;Signalling&nbsp;packets&nbsp;that&nbsp;are&nbsp;deemed&nbsp;critical&nbsp;(time-sensitive)&nbsp;for&nbsp;the&nbsp;real&nbsp;time&nbsp;operation&nbsp;should&nbsp;have&nbsp;in&nbsp;the&nbsp;IP&nbsp;network.&nbsp;The&nbsp;traffic&nbsp;classes&nbsp;recommended&nbsp;in&nbsp;the&nbsp;DiffServ&nbsp;<br>
RFCs&nbsp;map&nbsp;to&nbsp;a&nbsp;decimal&nbsp;value&nbsp;between&nbsp;0&nbsp;and&nbsp;63.&nbsp;Cisco&nbsp;recommends&nbsp;you&nbsp;use&nbsp;CS3&nbsp;for&nbsp;Signalling.&nbsp;<br>
CS3&nbsp;equals&nbsp;the&nbsp;decimal&nbsp;value&nbsp;24.<br>
The&nbsp;priority&nbsp;set&nbsp;here&nbsp;might&nbsp;be&nbsp;overridden&nbsp;when&nbsp;packets&nbsp;are&nbsp;leaving&nbsp;the&nbsp;network&nbsp;controlled&nbsp;by&nbsp;<br>
the&nbsp;local&nbsp;network&nbsp;administrator<br>
Usage:&nbsp;Integer&nbsp;(0..63)&nbsp;,&nbsp;set&nbsp;Signalling&nbsp;packet&nbsp;priority,&nbsp;0&nbsp;means&nbsp;'best-effort',&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN,&nbsp;USER</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_network_qos_diffserv_video"><strong>set_network_qos_diffserv_video</strong></a>(self, video_priority: int = 34, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;This&nbsp;setting&nbsp;takes&nbsp;effect&nbsp;only&nbsp;if&nbsp;Network&nbsp;QoS&nbsp;Mode&nbsp;is&nbsp;set&nbsp;to&nbsp;Diffserv.<br>
Define&nbsp;which&nbsp;priority&nbsp;Video&nbsp;packets&nbsp;should&nbsp;have&nbsp;in&nbsp;the&nbsp;IP&nbsp;network.&nbsp;The&nbsp;packets&nbsp;of&nbsp;the&nbsp;presentation&nbsp;channel&nbsp;(shared&nbsp;content)&nbsp;are&nbsp;also&nbsp;in&nbsp;the&nbsp;Video&nbsp;packet&nbsp;category.&nbsp;The&nbsp;traffic&nbsp;classes&nbsp;<br>
recommended&nbsp;in&nbsp;the&nbsp;DiffServ&nbsp;RFCs&nbsp;map&nbsp;to&nbsp;a&nbsp;decimal&nbsp;value&nbsp;between&nbsp;0&nbsp;and&nbsp;63.&nbsp;Cisco&nbsp;recommends&nbsp;<br>
you&nbsp;use&nbsp;AF41&nbsp;for&nbsp;Video.&nbsp;AF41&nbsp;equals&nbsp;the&nbsp;decimal&nbsp;value&nbsp;34.<br>
The&nbsp;priority&nbsp;set&nbsp;here&nbsp;might&nbsp;be&nbsp;overridden&nbsp;when&nbsp;packets&nbsp;are&nbsp;leaving&nbsp;the&nbsp;network&nbsp;controlled&nbsp;by&nbsp;<br>
the&nbsp;local&nbsp;network&nbsp;administrator<br>
Usage:&nbsp;Integer&nbsp;(0..63)&nbsp;,&nbsp;set&nbsp;Video&nbsp;packet&nbsp;priority,&nbsp;0&nbsp;means&nbsp;'best-effort',&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN,&nbsp;USER</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_network_qos_mode"><strong>set_network_qos_mode</strong></a>(self, mode: str, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;The&nbsp;QoS&nbsp;(Quality&nbsp;of&nbsp;Service)&nbsp;is&nbsp;a&nbsp;method&nbsp;which&nbsp;handles&nbsp;the&nbsp;priority&nbsp;of&nbsp;audio,&nbsp;video&nbsp;and&nbsp;other&nbsp;<br>
data&nbsp;in&nbsp;the&nbsp;network.&nbsp;The&nbsp;QoS&nbsp;settings&nbsp;must&nbsp;be&nbsp;supported&nbsp;by&nbsp;the&nbsp;infrastructure.&nbsp;Diffserv&nbsp;<br>
(Differentiated&nbsp;Services)&nbsp;is&nbsp;a&nbsp;networking&nbsp;architecture&nbsp;that&nbsp;specifies&nbsp;a&nbsp;simple,&nbsp;scalable&nbsp;and&nbsp;<br>
coarse-grained&nbsp;mechanism&nbsp;for&nbsp;classifying&nbsp;and&nbsp;managing&nbsp;network&nbsp;traffic.&nbsp;It&nbsp;provides&nbsp;QoS&nbsp;priorities&nbsp;on&nbsp;IP&nbsp;networks.<br>
Usage:&nbsp;Off/Diffserv&nbsp;,Requires&nbsp;user&nbsp;role:&nbsp;ADMIN,&nbsp;USER<br>
&nbsp;<br>
Off:&nbsp;No&nbsp;QoS&nbsp;method&nbsp;is&nbsp;used.&nbsp;<br>
Diffserv:&nbsp;The&nbsp;Network&nbsp;QoS&nbsp;Diffserv&nbsp;Audio,&nbsp;Network&nbsp;QoS&nbsp;Diffserv&nbsp;Video,&nbsp;Network&nbsp;QoS&nbsp;<br>
Diffserv&nbsp;Data,&nbsp;Network&nbsp;QoS&nbsp;Diffserv&nbsp;Signalling,&nbsp;Network&nbsp;QoS&nbsp;Diffserv&nbsp;ICMPv6&nbsp;and&nbsp;<br>
Network&nbsp;QoS&nbsp;Diffserv&nbsp;NTP&nbsp;settings&nbsp;are&nbsp;used&nbsp;to&nbsp;prioritize&nbsp;packets</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_network_speed"><strong>set_network_speed</strong></a>(self, speed: str = 'Auto', output_debug=False)</dt><dd><tt>Description:&nbsp;Define&nbsp;the&nbsp;Ethernet&nbsp;link&nbsp;speed.&nbsp;We&nbsp;recommend&nbsp;not&nbsp;to&nbsp;change&nbsp;from&nbsp;the&nbsp;default&nbsp;value,&nbsp;which&nbsp;<br>
negotiates&nbsp;with&nbsp;the&nbsp;network&nbsp;to&nbsp;set&nbsp;the&nbsp;speed&nbsp;automatically.&nbsp;If&nbsp;you&nbsp;do&nbsp;not&nbsp;use&nbsp;auto-negotiation,&nbsp;<br>
make&nbsp;sure&nbsp;that&nbsp;the&nbsp;speed&nbsp;you&nbsp;choose&nbsp;is&nbsp;supported&nbsp;by&nbsp;the&nbsp;closest&nbsp;switch&nbsp;in&nbsp;your&nbsp;network&nbsp;<br>
infrastructure.<br>
Usage:&nbsp;Auto/10half/10full/100half/100full/1000full&nbsp;,&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN,&nbsp;INTEGRATOR<br>
10half:&nbsp;Force&nbsp;link&nbsp;to&nbsp;10&nbsp;Mbps&nbsp;half-duplex.<br>
10full:&nbsp;Force&nbsp;link&nbsp;to&nbsp;10&nbsp;Mbps&nbsp;full-duplex.<br>
100half:&nbsp;Force&nbsp;link&nbsp;to&nbsp;100&nbsp;Mbps&nbsp;half-duplex.<br>
100full:&nbsp;Force&nbsp;link&nbsp;to&nbsp;100&nbsp;Mbps&nbsp;full-duplex.<br>
1000full:&nbsp;Force&nbsp;link&nbsp;to&nbsp;1&nbsp;Gbps&nbsp;full-duplex</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_ntp_manual_mode"><strong>set_ntp_manual_mode</strong></a>(self, address: str, order: int = 1, output_debug: bool = False)</dt></dl>

<dl><dt><a name="Cisco_RoomOS-set_ntp_mode"><strong>set_ntp_mode</strong></a>(self, mode: str, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;The&nbsp;Network&nbsp;Time&nbsp;Protocol&nbsp;(NTP)&nbsp;is&nbsp;used&nbsp;to&nbsp;synchronize&nbsp;the&nbsp;device's&nbsp;time&nbsp;and&nbsp;date&nbsp;to&nbsp;a&nbsp;reference&nbsp;time&nbsp;server.&nbsp;The&nbsp;time&nbsp;server&nbsp;will&nbsp;be&nbsp;queried&nbsp;regularly&nbsp;for&nbsp;time&nbsp;updates.<br>
Usage:&nbsp;Auto/Manual/Off&nbsp;,&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_people_count_out_of_call_mode"><strong>set_people_count_out_of_call_mode</strong></a>(self, mode: str, output_debug: bool = False)</dt><dd><tt>By&nbsp;using&nbsp;face&nbsp;detection,&nbsp;the&nbsp;device&nbsp;has&nbsp;the&nbsp;capability&nbsp;to&nbsp;find&nbsp;how&nbsp;many&nbsp;persons&nbsp;are&nbsp;in&nbsp;the&nbsp;<br>
room.&nbsp;By&nbsp;default,&nbsp;the&nbsp;device&nbsp;only&nbsp;counts&nbsp;people&nbsp;when&nbsp;in&nbsp;a&nbsp;call,&nbsp;or&nbsp;when&nbsp;displaying&nbsp;the&nbsp;self-view&nbsp;<br>
picture.<br>
Codec&nbsp;Plus,&nbsp;Codec&nbsp;Pro:&nbsp;Applies&nbsp;only&nbsp;when&nbsp;the&nbsp;device&nbsp;has&nbsp;a&nbsp;Cisco&nbsp;Quad&nbsp;Camera&nbsp;connected.<br>
Usage:&nbsp;On/Off&nbsp;,Requires&nbsp;user&nbsp;role:&nbsp;ADMIN,&nbsp;INTEGRATOR,&nbsp;USER</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_people_presence_detector_mode"><strong>set_people_presence_detector_mode</strong></a>(self, mode: str, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;The&nbsp;device&nbsp;has&nbsp;the&nbsp;capability&nbsp;to&nbsp;find&nbsp;whether&nbsp;or&nbsp;not&nbsp;people&nbsp;are&nbsp;present&nbsp;in&nbsp;the&nbsp;room,&nbsp;and&nbsp;report&nbsp;<br>
the&nbsp;result&nbsp;in&nbsp;the&nbsp;RoomAnalytics&nbsp;PeoplePresence&nbsp;status.&nbsp;The&nbsp;feature&nbsp;is&nbsp;based&nbsp;on&nbsp;ultrasound.&nbsp;<br>
Read&nbsp;the&nbsp;status&nbsp;description&nbsp;for&nbsp;more&nbsp;details.<br>
Ultrasound&nbsp;signals&nbsp;for&nbsp;presence&nbsp;detection&nbsp;are&nbsp;not&nbsp;emitted&nbsp;when&nbsp;both&nbsp;this&nbsp;setting&nbsp;AND&nbsp;<br>
the&nbsp;Standby&nbsp;WakeupOnMotionDetection&nbsp;setting&nbsp;are&nbsp;switched&nbsp;Off.&nbsp;The&nbsp;Audio&nbsp;Ultrasound&nbsp;<br>
MaxVolume&nbsp;and&nbsp;Proximity&nbsp;Mode&nbsp;settings&nbsp;has&nbsp;no&nbsp;effect&nbsp;on&nbsp;presence&nbsp;detection<br>
Usage:&nbsp;On/&nbsp;Off&nbsp;,&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN,&nbsp;INTEGRATOR,&nbsp;USER</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_provisioning_login_name"><strong>set_provisioning_login_name</strong></a>(self, name: str, output_debug: bool = False)</dt><dd><tt>Desscription:&nbsp;This&nbsp;is&nbsp;the&nbsp;username&nbsp;part&nbsp;of&nbsp;the&nbsp;credentials&nbsp;used&nbsp;to&nbsp;authenticate&nbsp;the&nbsp;device&nbsp;with&nbsp;the&nbsp;provisioning&nbsp;server.&nbsp;<br>
This&nbsp;setting&nbsp;must&nbsp;be&nbsp;used&nbsp;when&nbsp;required&nbsp;by&nbsp;the&nbsp;provisioning&nbsp;server<br>
Usage:&nbsp;&nbsp;Suppy&nbsp;login&nbsp;name&nbsp;,Requires&nbsp;user&nbsp;role:&nbsp;ADMIN,&nbsp;USER</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_provisioning_login_password"><strong>set_provisioning_login_password</strong></a>(self, password: str, output_debug: bool = False)</dt><dd><tt>Desscription:&nbsp;This&nbsp;is&nbsp;the&nbsp;password&nbsp;part&nbsp;of&nbsp;the&nbsp;credentials&nbsp;used&nbsp;to&nbsp;authenticate&nbsp;the&nbsp;device&nbsp;with&nbsp;the&nbsp;provisioning&nbsp;server.&nbsp;<br>
This&nbsp;setting&nbsp;must&nbsp;be&nbsp;used&nbsp;when&nbsp;required&nbsp;by&nbsp;the&nbsp;provisioning&nbsp;server<br>
Usage:&nbsp;&nbsp;Supply&nbsp;password&nbsp;,Requires&nbsp;user&nbsp;role:&nbsp;ADMIN,&nbsp;USER</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_provisioning_mode"><strong>set_provisioning_mode</strong></a>(self, mode: str, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;It&nbsp;is&nbsp;possible&nbsp;to&nbsp;configure&nbsp;a&nbsp;device&nbsp;using&nbsp;a&nbsp;provisioning&nbsp;system&nbsp;(external&nbsp;manager).&nbsp;This&nbsp;allows&nbsp;<br>
video&nbsp;conferencing&nbsp;network&nbsp;administrators&nbsp;to&nbsp;manage&nbsp;many&nbsp;devices&nbsp;simultaneously.&nbsp;With&nbsp;this&nbsp;<br>
setting&nbsp;you&nbsp;choose&nbsp;which&nbsp;type&nbsp;of&nbsp;provisioning&nbsp;system&nbsp;to&nbsp;use.&nbsp;Provisioning&nbsp;can&nbsp;also&nbsp;be&nbsp;switched&nbsp;<br>
off.&nbsp;Contact&nbsp;your&nbsp;provisioning&nbsp;system&nbsp;provider/representative&nbsp;for&nbsp;more&nbsp;information.<br>
Usage:&nbsp;Off/Auto/CUCM/Edge/Webex/WebexCalling/TMS/VCS&nbsp;,&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN,&nbsp;USER</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_provisioning_tls_verify"><strong>set_provisioning_tls_verify</strong></a>(self, mode: str, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;This&nbsp;setting&nbsp;applies&nbsp;when&nbsp;a&nbsp;video&nbsp;conferencing&nbsp;device&nbsp;connects&nbsp;to&nbsp;a&nbsp;provisioning&nbsp;server&nbsp;via&nbsp;<br>
HTTPS.<br>
Before&nbsp;establishing&nbsp;a&nbsp;connection&nbsp;between&nbsp;the&nbsp;device&nbsp;and&nbsp;the&nbsp;HTTPS&nbsp;server,&nbsp;the&nbsp;device&nbsp;checks&nbsp;<br>
if&nbsp;the&nbsp;certificate&nbsp;of&nbsp;the&nbsp;server&nbsp;is&nbsp;signed&nbsp;by&nbsp;a&nbsp;trusted&nbsp;Certificate&nbsp;Authority&nbsp;(CA).&nbsp;The&nbsp;CA&nbsp;certificate&nbsp;must&nbsp;be&nbsp;included&nbsp;in&nbsp;the&nbsp;CA&nbsp;list&nbsp;on&nbsp;the&nbsp;device,&nbsp;either&nbsp;pre-installed&nbsp;or&nbsp;manually&nbsp;uploaded&nbsp;<br>
using&nbsp;the&nbsp;web&nbsp;interface&nbsp;or&nbsp;API.<br>
In&nbsp;general,&nbsp;the&nbsp;minimum&nbsp;TLS&nbsp;(Transport&nbsp;Layer&nbsp;Security)&nbsp;version&nbsp;for&nbsp;the&nbsp;HTTPS&nbsp;connection&nbsp;is&nbsp;1.1.&nbsp;<br>
There&nbsp;are&nbsp;two&nbsp;exceptions&nbsp;to&nbsp;this&nbsp;rule:&nbsp;1)&nbsp;For&nbsp;compatibility&nbsp;reasons,&nbsp;the&nbsp;minimum&nbsp;TLS&nbsp;version&nbsp;is&nbsp;<br>
1.0&nbsp;for&nbsp;devices&nbsp;that&nbsp;are&nbsp;registered&nbsp;to&nbsp;CUCM.&nbsp;2)&nbsp;Devices&nbsp;registered&nbsp;to&nbsp;the&nbsp;Webex&nbsp;cloud&nbsp;service&nbsp;<br>
always&nbsp;use&nbsp;version&nbsp;1.2.<br>
Usage:&nbsp;Off/On&nbsp;,&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN,&nbsp;USER</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_provisioning_webex_edge"><strong>set_provisioning_webex_edge</strong></a>(self, mode: str, output_debug: bool = False)</dt><dd><tt>Define&nbsp;if&nbsp;the&nbsp;device&nbsp;is&nbsp;linked&nbsp;to&nbsp;Webex&nbsp;Edge&nbsp;for&nbsp;Devices,&nbsp;which&nbsp;gives&nbsp;access&nbsp;to&nbsp;select&nbsp;Webex&nbsp;<br>
cloud&nbsp;services.<br>
The&nbsp;setting&nbsp;applies&nbsp;only&nbsp;to&nbsp;devices&nbsp;that&nbsp;are&nbsp;registered&nbsp;to&nbsp;an&nbsp;on-premises&nbsp;service<br>
Usage:&nbsp;Off/On,&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN,&nbsp;USER</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_proximity_alternate_port"><strong>set_proximity_alternate_port</strong></a>(self, mode: str, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;This&nbsp;setting&nbsp;applies&nbsp;only&nbsp;when&nbsp;NetworkServices&nbsp;HTTP&nbsp;Mode&nbsp;is&nbsp;set&nbsp;to&nbsp;HTTP+HTTPS&nbsp;or&nbsp;HTTPS.<br>
By&nbsp;default,&nbsp;Proximity&nbsp;connections&nbsp;use&nbsp;TCP&nbsp;port&nbsp;443.&nbsp;Use&nbsp;this&nbsp;setting&nbsp;to&nbsp;allow&nbsp;Proximity&nbsp;<br>
connections&nbsp;also&nbsp;on&nbsp;port&nbsp;65533<br>
Usage:&nbsp;True/&nbsp;False,&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_proximity_contentshare_from_clients"><strong>set_proximity_contentshare_from_clients</strong></a>(self, mode: str, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;Enable&nbsp;or&nbsp;disable&nbsp;content&nbsp;sharing&nbsp;from&nbsp;Cisco&nbsp;collaboration&nbsp;clients.&nbsp;When&nbsp;this&nbsp;setting&nbsp;is&nbsp;enabled,&nbsp;<br>
you&nbsp;can&nbsp;share&nbsp;content&nbsp;from&nbsp;a&nbsp;Cisco&nbsp;collaboration&nbsp;client&nbsp;wirelessly&nbsp;on&nbsp;the&nbsp;device,&nbsp;e.g.&nbsp;share&nbsp;your&nbsp;<br>
laptop&nbsp;screen.&nbsp;This&nbsp;service&nbsp;is&nbsp;supported&nbsp;by&nbsp;laptops&nbsp;(OS&nbsp;X&nbsp;and&nbsp;Windows).&nbsp;Proximity&nbsp;Mode&nbsp;must&nbsp;<br>
be&nbsp;On&nbsp;for&nbsp;this&nbsp;setting&nbsp;to&nbsp;take&nbsp;any&nbsp;effect.<br>
Usage:&nbsp;Enabled/&nbsp;Disabled&nbsp;,&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN,&nbsp;USER</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_proximity_mode"><strong>set_proximity_mode</strong></a>(self, mode: str, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;The&nbsp;Proximity&nbsp;Mode&nbsp;setting&nbsp;has&nbsp;no&nbsp;effect&nbsp;for&nbsp;devices&nbsp;that&nbsp;are&nbsp;registered&nbsp;to&nbsp;the&nbsp;Webex&nbsp;cloud&nbsp;<br>
service.&nbsp;To&nbsp;prevent&nbsp;a&nbsp;cloud&nbsp;registered&nbsp;device&nbsp;from&nbsp;sending&nbsp;ultrasound&nbsp;pairing&nbsp;messages,&nbsp;you&nbsp;<br>
must&nbsp;set&nbsp;Audio&nbsp;Ultrasound&nbsp;MaxVolume&nbsp;to&nbsp;0.<br>
For&nbsp;devices&nbsp;registered&nbsp;on-premises,&nbsp;the&nbsp;Proximity&nbsp;Mode&nbsp;setting&nbsp;determines&nbsp;whether&nbsp;the&nbsp;<br>
device&nbsp;will&nbsp;emit&nbsp;ultrasound&nbsp;pairing&nbsp;messages&nbsp;or&nbsp;not.&nbsp;When&nbsp;the&nbsp;device&nbsp;emits&nbsp;ultrasound&nbsp;pairing&nbsp;<br>
messages,&nbsp;Cisco&nbsp;collaboration&nbsp;clients&nbsp;can&nbsp;detect&nbsp;that&nbsp;they&nbsp;are&nbsp;close&nbsp;to&nbsp;the&nbsp;device.&nbsp;<br>
In&nbsp;order&nbsp;to&nbsp;use&nbsp;a&nbsp;client,&nbsp;at&nbsp;least&nbsp;one&nbsp;of&nbsp;the&nbsp;Proximity&nbsp;services&nbsp;must&nbsp;be&nbsp;enabled&nbsp;(refer&nbsp;to&nbsp;the&nbsp;<br>
Proximity&nbsp;Services&nbsp;settings)&nbsp;as&nbsp;well.&nbsp;In&nbsp;general,&nbsp;Cisco&nbsp;recommends&nbsp;enabling&nbsp;all&nbsp;the&nbsp;Proximity&nbsp;<br>
services.<br>
The&nbsp;Proximity&nbsp;Mode&nbsp;and&nbsp;Audio&nbsp;Ultrasound&nbsp;MaxVolume&nbsp;settings&nbsp;only&nbsp;affect&nbsp;ultrasound&nbsp;pairing&nbsp;<br>
messages.&nbsp;To&nbsp;stop&nbsp;all&nbsp;ultrasound&nbsp;emissions,&nbsp;the&nbsp;RoomAnalytics&nbsp;PeoplePresenceDetector&nbsp;and&nbsp;<br>
Standby&nbsp;WakeupOnMotionDetection&nbsp;settings&nbsp;must&nbsp;also&nbsp;be&nbsp;switched&nbsp;Off.<br>
Usage:&nbsp;Off/On&nbsp;,&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN,&nbsp;USER</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_proximity_services_callcontrol"><strong>set_proximity_services_callcontrol</strong></a>(self, mode: str, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;Enable&nbsp;or&nbsp;disable&nbsp;basic&nbsp;call&nbsp;control&nbsp;features&nbsp;on&nbsp;Cisco&nbsp;collaboration&nbsp;clients.&nbsp;When&nbsp;this&nbsp;setting&nbsp;is&nbsp;<br>
enabled,&nbsp;you&nbsp;are&nbsp;able&nbsp;to&nbsp;control&nbsp;a&nbsp;call&nbsp;using&nbsp;a&nbsp;Cisco&nbsp;collaboration&nbsp;client&nbsp;(for&nbsp;example&nbsp;dial,&nbsp;mute,&nbsp;<br>
adjust&nbsp;volume&nbsp;and&nbsp;hang&nbsp;up).&nbsp;This&nbsp;service&nbsp;is&nbsp;supported&nbsp;by&nbsp;mobile&nbsp;devices&nbsp;(iOS&nbsp;and&nbsp;Android).&nbsp;<br>
Proximity&nbsp;Mode&nbsp;must&nbsp;be&nbsp;On&nbsp;for&nbsp;this&nbsp;setting&nbsp;to&nbsp;take&nbsp;any&nbsp;effect.<br>
Usage:&nbsp;Enabled/Disabled,&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN,&nbsp;USER</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_reverberation_time_interval"><strong>set_reverberation_time_interval</strong></a>(self, interval: int = 1800, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;Defines&nbsp;how&nbsp;often&nbsp;the&nbsp;RT60&nbsp;will&nbsp;be&nbsp;measured&nbsp;and&nbsp;reported&nbsp;to&nbsp;the&nbsp;RoomAnalytics&nbsp;status.&nbsp;The&nbsp;<br>
interval&nbsp;is&nbsp;in&nbsp;seconds.<br>
The&nbsp;RoomAnalytics&nbsp;ReverberationTime&nbsp;Mode&nbsp;configuration&nbsp;must&nbsp;be&nbsp;enabled&nbsp;to&nbsp;set&nbsp;the&nbsp;interval.<br>
Usage:&nbsp;Supply&nbsp;interval&nbsp;value&nbsp;(60-3600),&nbsp;default&nbsp;=&nbsp;1800,&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN,&nbsp;INTEGRATOR,&nbsp;USER</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_reverberation_time_mode"><strong>set_reverberation_time_mode</strong></a>(self, mode: str, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;Reverberation&nbsp;time&nbsp;is&nbsp;a&nbsp;measure&nbsp;of&nbsp;how&nbsp;fast&nbsp;a&nbsp;sound&nbsp;will&nbsp;"fade&nbsp;away"&nbsp;or&nbsp;decay&nbsp;in&nbsp;a&nbsp;room.<br>
This&nbsp;is&nbsp;highly&nbsp;related&nbsp;to&nbsp;the&nbsp;perception&nbsp;of&nbsp;the&nbsp;acoustic&nbsp;quality&nbsp;of&nbsp;a&nbsp;room.<br>
The&nbsp;Cisco&nbsp;Webex&nbsp;devices&nbsp;are&nbsp;capable&nbsp;of&nbsp;measuring&nbsp;the&nbsp;reverberation&nbsp;time,&nbsp;RT60,&nbsp;directly&nbsp;from&nbsp;<br>
the&nbsp;acoustic&nbsp;echo&nbsp;canceller.<br>
As&nbsp;opposed&nbsp;to&nbsp;traditional&nbsp;reverberation&nbsp;time&nbsp;measurement&nbsp;where&nbsp;it&nbsp;is&nbsp;required&nbsp;to&nbsp;emit&nbsp;a&nbsp;noise&nbsp;<br>
or&nbsp;impulse&nbsp;signal&nbsp;in&nbsp;the&nbsp;room,&nbsp;the&nbsp;Cisco&nbsp;device&nbsp;will&nbsp;measure&nbsp;RT60&nbsp;as&nbsp;a&nbsp;“silent&nbsp;measurement”.<br>
Due&nbsp;to&nbsp;the&nbsp;silent&nbsp;measurement&nbsp;behavior,&nbsp;the&nbsp;RT60&nbsp;values&nbsp;will&nbsp;be&nbsp;indicative&nbsp;and&nbsp;not&nbsp;strictly&nbsp;<br>
correct&nbsp;according&nbsp;to&nbsp;the&nbsp;ISO&nbsp;3382-2&nbsp;standard.<br>
The&nbsp;measurements&nbsp;will&nbsp;measure&nbsp;the&nbsp;RT60&nbsp;values&nbsp;for&nbsp;each&nbsp;octave&nbsp;band&nbsp;from&nbsp;125&nbsp;Hz&nbsp;to&nbsp;4&nbsp;kHz.<br>
Usage:&nbsp;On/&nbsp;Off,&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN,&nbsp;INTEGRATOR,&nbsp;USER</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_sip_anat"><strong>set_sip_anat</strong></a>(self, mode: str = 'On', output_debug: bool = False)</dt><dd><tt>Description:&nbsp;ANAT&nbsp;(Alternative&nbsp;Network&nbsp;Address&nbsp;Types)&nbsp;enables&nbsp;media&nbsp;negotiation&nbsp;for&nbsp;multiple&nbsp;addresses&nbsp;<br>
and&nbsp;address&nbsp;types,&nbsp;as&nbsp;specified&nbsp;in&nbsp;<a href="http://www.rfc-editor.org/rfc/rfc4091.txt">RFC&nbsp;4091</a>.<br>
Usage:&nbsp;Off/On,&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_sip_auth_password"><strong>set_sip_auth_password</strong></a>(self, password: str, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;This&nbsp;is&nbsp;the&nbsp;password&nbsp;part&nbsp;of&nbsp;the&nbsp;credentials&nbsp;used&nbsp;to&nbsp;authenticate&nbsp;towards&nbsp;the&nbsp;SIP&nbsp;proxy<br>
Usage:&nbsp;String&nbsp;(0..128),&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_sip_auth_username"><strong>set_sip_auth_username</strong></a>(self, name: str, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;This&nbsp;is&nbsp;the&nbsp;username&nbsp;part&nbsp;of&nbsp;the&nbsp;credentials&nbsp;used&nbsp;to&nbsp;authenticate&nbsp;towards&nbsp;the&nbsp;SIP&nbsp;proxy<br>
Usage:&nbsp;String&nbsp;(0..128),&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_sip_default_transport"><strong>set_sip_default_transport</strong></a>(self, protocol: str, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;Select&nbsp;the&nbsp;transport&nbsp;protocol&nbsp;to&nbsp;be&nbsp;used&nbsp;over&nbsp;the&nbsp;LAN<br>
Usage:&nbsp;Auto/TCP/Tls/UDP,&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_sip_display_name"><strong>set_sip_display_name</strong></a>(self, name: str, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;When&nbsp;configured&nbsp;the&nbsp;incoming&nbsp;call&nbsp;will&nbsp;report&nbsp;the&nbsp;display&nbsp;name&nbsp;instead&nbsp;of&nbsp;the&nbsp;SIP&nbsp;URI.<br>
Usage:&nbsp;String&nbsp;(0,&nbsp;550),&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_sip_ice_default_candidate"><strong>set_sip_ice_default_candidate</strong></a>(self, mode: str = 'Host', output_debug=False)</dt><dd><tt>Description:&nbsp;The&nbsp;ICE&nbsp;protocol&nbsp;needs&nbsp;some&nbsp;time&nbsp;to&nbsp;reach&nbsp;a&nbsp;conclusion&nbsp;about&nbsp;which&nbsp;media&nbsp;route&nbsp;to&nbsp;use&nbsp;(up&nbsp;to&nbsp;<br>
the&nbsp;first&nbsp;5&nbsp;seconds&nbsp;of&nbsp;a&nbsp;call).&nbsp;During&nbsp;this&nbsp;period&nbsp;media&nbsp;for&nbsp;the&nbsp;device&nbsp;will&nbsp;be&nbsp;sent&nbsp;to&nbsp;the&nbsp;Default&nbsp;<br>
Candidate&nbsp;as&nbsp;defined&nbsp;in&nbsp;this&nbsp;setting.<br>
Usage:&nbsp;Host/Rflx/Relay,&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_sip_ice_mode"><strong>set_sip_ice_mode</strong></a>(self, mode: str = 'Auto', output_debug=False)</dt><dd><tt>Description:&nbsp;ICE&nbsp;(Interactive&nbsp;Connectivity&nbsp;Establishment,&nbsp;<a href="http://www.rfc-editor.org/rfc/rfc5245.txt">RFC&nbsp;5245</a>)&nbsp;is&nbsp;a&nbsp;NAT&nbsp;traversal&nbsp;solution&nbsp;that&nbsp;the&nbsp;<br>
devices&nbsp;can&nbsp;use&nbsp;to&nbsp;discover&nbsp;the&nbsp;optimized&nbsp;media&nbsp;path.&nbsp;Thus&nbsp;the&nbsp;shortest&nbsp;route&nbsp;for&nbsp;audio&nbsp;and&nbsp;<br>
video&nbsp;is&nbsp;always&nbsp;secured&nbsp;between&nbsp;the&nbsp;devices.&nbsp;Initially&nbsp;STUN&nbsp;(Session&nbsp;Traversal&nbsp;Utilities&nbsp;for&nbsp;NAT)&nbsp;<br>
messages&nbsp;are&nbsp;exchanged&nbsp;when&nbsp;setting&nbsp;up&nbsp;the&nbsp;media&nbsp;path.<br>
Usage:&nbsp;Auto/Off/On&nbsp;,&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_sip_listen_port_mode"><strong>set_sip_listen_port_mode</strong></a>(self, mode: str, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;Turn&nbsp;on&nbsp;or&nbsp;off&nbsp;the&nbsp;listening&nbsp;for&nbsp;incoming&nbsp;connections&nbsp;on&nbsp;the&nbsp;SIP&nbsp;TCP/UDP&nbsp;ports.&nbsp;If&nbsp;turned&nbsp;off,&nbsp;<br>
the&nbsp;device&nbsp;will&nbsp;only&nbsp;be&nbsp;reachable&nbsp;through&nbsp;a&nbsp;SIP&nbsp;Proxy&nbsp;(CUCM&nbsp;or&nbsp;VCS).&nbsp;As&nbsp;a&nbsp;security&nbsp;measure,&nbsp;<br>
SIP&nbsp;ListenPort&nbsp;should&nbsp;be&nbsp;Off&nbsp;when&nbsp;the&nbsp;device&nbsp;is&nbsp;registered&nbsp;to&nbsp;a&nbsp;SIP&nbsp;Proxy<br>
Usage:&nbsp;Auto/Off/On&nbsp;,&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_sip_mode"><strong>set_sip_mode</strong></a>(self, mode: str, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;SNMP&nbsp;(Simple&nbsp;Network&nbsp;Management&nbsp;Protocol)&nbsp;is&nbsp;used&nbsp;by&nbsp;network&nbsp;management&nbsp;systems&nbsp;to&nbsp;<br>
monitor&nbsp;and&nbsp;manage&nbsp;devices&nbsp;such&nbsp;as&nbsp;routers,&nbsp;servers,&nbsp;and&nbsp;switches,&nbsp;that&nbsp;are&nbsp;connected&nbsp;to&nbsp;the&nbsp;<br>
IP&nbsp;network.&nbsp;SNMP&nbsp;exposes&nbsp;management&nbsp;data&nbsp;in&nbsp;the&nbsp;form&nbsp;of&nbsp;variables&nbsp;on&nbsp;the&nbsp;managed&nbsp;devices,&nbsp;<br>
which&nbsp;describe&nbsp;the&nbsp;device&nbsp;status&nbsp;and&nbsp;configuration.&nbsp;These&nbsp;variables&nbsp;can&nbsp;then&nbsp;be&nbsp;remotely&nbsp;<br>
queried,&nbsp;and&nbsp;sometimes&nbsp;set,&nbsp;by&nbsp;managing&nbsp;applications<br>
Usage:&nbsp;Off/ReadOnly/ReadWrite&nbsp;,&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN,&nbsp;INTEGRATOR</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_snmp_community_name"><strong>set_snmp_community_name</strong></a>(self, community_name: str, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;Define&nbsp;the&nbsp;name&nbsp;of&nbsp;the&nbsp;SNMP&nbsp;community.&nbsp;The&nbsp;SNMP&nbsp;community&nbsp;name&nbsp;is&nbsp;used&nbsp;to&nbsp;authenticate&nbsp;<br>
SNMP&nbsp;requests.&nbsp;If&nbsp;an&nbsp;SNMP&nbsp;request&nbsp;from&nbsp;a&nbsp;management&nbsp;system&nbsp;does&nbsp;not&nbsp;include&nbsp;a&nbsp;matching&nbsp;<br>
community&nbsp;name&nbsp;(case&nbsp;sensitive),&nbsp;the&nbsp;message&nbsp;is&nbsp;dropped&nbsp;and&nbsp;the&nbsp;SNMP&nbsp;agent&nbsp;in&nbsp;the&nbsp;video&nbsp;<br>
device&nbsp;will&nbsp;not&nbsp;send&nbsp;a&nbsp;response.&nbsp;<br>
If&nbsp;you&nbsp;have&nbsp;the&nbsp;Cisco&nbsp;TelePresence&nbsp;Management&nbsp;Suite&nbsp;(TMS)&nbsp;you&nbsp;must&nbsp;make&nbsp;sure&nbsp;the&nbsp;same&nbsp;<br>
SNMP&nbsp;community&nbsp;is&nbsp;configured&nbsp;there.<br>
Usage:&nbsp;Supply&nbsp;string&nbsp;of&nbsp;community&nbsp;name&nbsp;,&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN,&nbsp;INTEGRATOR</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_snmp_location"><strong>set_snmp_location</strong></a>(self, system_location: str, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;Define&nbsp;location&nbsp;information&nbsp;that&nbsp;SNMP&nbsp;servers&nbsp;can&nbsp;use<br>
Usage:&nbsp;Supply&nbsp;System&nbsp;Location,&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN,&nbsp;INTEGRATOR</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_snmp_system_contact"><strong>set_snmp_system_contact</strong></a>(self, system_contact: str, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;Define&nbsp;contact&nbsp;information&nbsp;that&nbsp;SNMP&nbsp;servers&nbsp;can&nbsp;use<br>
Usage:&nbsp;Supply&nbsp;string&nbsp;of&nbsp;contact&nbsp;details&nbsp;,&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN,&nbsp;INTEGRATOR</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_ssh_key_algorithm"><strong>set_ssh_key_algorithm</strong></a>(self, algorithm: str, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;Choose&nbsp;the&nbsp;cryptographic&nbsp;algorithm&nbsp;that&nbsp;shall&nbsp;be&nbsp;used&nbsp;for&nbsp;the&nbsp;SSH&nbsp;host&nbsp;key.&nbsp;Choices&nbsp;are&nbsp;<br>
RSA&nbsp;(Rivest–Shamir–Adleman)&nbsp;with&nbsp;2048&nbsp;bits&nbsp;keysize,&nbsp;ECDSA&nbsp;(Elliptic&nbsp;Curve&nbsp;Digital&nbsp;Signature&nbsp;<br>
Algorithm)&nbsp;with&nbsp;NIST&nbsp;curve&nbsp;P-384,&nbsp;and&nbsp;EdDSA&nbsp;(Edwards-curve&nbsp;Digital&nbsp;Signature&nbsp;Algorithm)&nbsp;with&nbsp;<br>
ed25519&nbsp;signature&nbsp;schema<br>
usage:ECDSA/RSA/ed25519&nbsp;,&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_ssh_mode"><strong>set_ssh_mode</strong></a>(self, mode: str, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;The&nbsp;SSH&nbsp;(or&nbsp;Secure&nbsp;Shell)&nbsp;protocol&nbsp;can&nbsp;provide&nbsp;secure&nbsp;encrypted&nbsp;communication&nbsp;between&nbsp;the&nbsp;<br>
video&nbsp;conferencing&nbsp;device&nbsp;and&nbsp;your&nbsp;local&nbsp;computer<br>
Usage:&nbsp;Off/On,&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_ssh_welcome_text"><strong>set_ssh_welcome_text</strong></a>(self, mode: str, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;Choose&nbsp;which&nbsp;information&nbsp;the&nbsp;user&nbsp;should&nbsp;see&nbsp;when&nbsp;logging&nbsp;on&nbsp;to&nbsp;the&nbsp;device&nbsp;through&nbsp;SSH<br>
Off:&nbsp;The&nbsp;welcome&nbsp;text&nbsp;is:&nbsp;Login&nbsp;successful<br>
On:&nbsp;The&nbsp;welcome&nbsp;text&nbsp;is:&nbsp;Welcome&nbsp;to&nbsp;&lt;system&nbsp;name&gt;;&nbsp;Software&nbsp;version;&nbsp;Software&nbsp;<br>
release&nbsp;date;&nbsp;Login&nbsp;successful.<br>
Usage:&nbsp;message&nbsp;in&nbsp;string&nbsp;format</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_standby_boot_action"><strong>set_standby_boot_action</strong></a>(self, camrea_pos: str, output_debug=False)</dt><dd><tt>Description:&nbsp;Define&nbsp;the&nbsp;camera&nbsp;position&nbsp;after&nbsp;a&nbsp;restart&nbsp;of&nbsp;the&nbsp;video&nbsp;conferencing&nbsp;device<br>
Usage:&nbsp;None/DefaultCameraPosition/RestoreCameraPosition,&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN,&nbsp;INTEGRATOR,&nbsp;USER</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_standby_control"><strong>set_standby_control</strong></a>(self, mode: str, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;Define&nbsp;whether&nbsp;the&nbsp;device&nbsp;should&nbsp;go&nbsp;into&nbsp;standby&nbsp;mode&nbsp;or&nbsp;not<br>
Usage:&nbsp;Off/On,&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN,&nbsp;INTEGRATOR</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_standby_delay"><strong>set_standby_delay</strong></a>(self, delay: int = 7, output_debug: bool = False)</dt><dd><tt>Descreiption:&nbsp;Define&nbsp;how&nbsp;long&nbsp;(in&nbsp;minutes)&nbsp;the&nbsp;device&nbsp;shall&nbsp;be&nbsp;in&nbsp;idle&nbsp;mode&nbsp;before&nbsp;it&nbsp;goes&nbsp;into&nbsp;standby&nbsp;mode.&nbsp;<br>
Requires&nbsp;the&nbsp;Standby&nbsp;Control&nbsp;to&nbsp;be&nbsp;enabled.<br>
Usage:&nbsp;Integer&nbsp;(1..480),&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN,&nbsp;INTEGRATOR</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_standby_signage_audio"><strong>set_standby_signage_audio</strong></a>(self, mode: str = 'Off', output_debug: bool = False)</dt><dd><tt>By&nbsp;default,&nbsp;a&nbsp;device&nbsp;does&nbsp;not&nbsp;play&nbsp;out&nbsp;audio&nbsp;in&nbsp;digital&nbsp;signage&nbsp;mode&nbsp;even&nbsp;if&nbsp;the&nbsp;web&nbsp;page&nbsp;has&nbsp;<br>
audio.&nbsp;You&nbsp;can&nbsp;use&nbsp;this&nbsp;setting&nbsp;to&nbsp;override&nbsp;the&nbsp;default&nbsp;behavior.<br>
Usage:&nbsp;Off/On&nbsp;,Requires&nbsp;user&nbsp;role:&nbsp;ADMIN,&nbsp;INTEGRATOR</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_standby_signage_mode"><strong>set_standby_signage_mode</strong></a>(self, mode: str = 'Off', output_debug: bool = False)</dt><dd><tt>Description:&nbsp;Content&nbsp;from&nbsp;a&nbsp;URL&nbsp;(a&nbsp;web&nbsp;page)&nbsp;can&nbsp;replace&nbsp;the&nbsp;traditional&nbsp;half-wake&nbsp;background&nbsp;image&nbsp;and&nbsp;<br>
information.&nbsp;This&nbsp;feature&nbsp;is&nbsp;called&nbsp;digital&nbsp;signage.&nbsp;Users&nbsp;can&nbsp;interact&nbsp;with&nbsp;the&nbsp;web&nbsp;page&nbsp;if&nbsp;the&nbsp;<br>
device&nbsp;has&nbsp;an&nbsp;interactive&nbsp;screen,&nbsp;for&nbsp;example&nbsp;click&nbsp;on&nbsp;a&nbsp;link&nbsp;or&nbsp;enter&nbsp;text&nbsp;in&nbsp;a&nbsp;form.<br>
The&nbsp;use&nbsp;of&nbsp;digital&nbsp;signage&nbsp;does&nbsp;not&nbsp;prevent&nbsp;the&nbsp;device&nbsp;from&nbsp;entering&nbsp;standby&nbsp;the&nbsp;normal&nbsp;way.&nbsp;<br>
Therefore,&nbsp;the&nbsp;Standby&nbsp;Delay&nbsp;setting&nbsp;determines&nbsp;for&nbsp;how&nbsp;long&nbsp;the&nbsp;digital&nbsp;signage&nbsp;is&nbsp;shown&nbsp;<br>
before&nbsp;the&nbsp;device&nbsp;goes&nbsp;into&nbsp;standby.<br>
Usage:&nbsp;Off/On,&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN,&nbsp;INTEGRATOR</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_standby_signage_refresh_interval"><strong>set_standby_signage_refresh_interval</strong></a>(self, interval: int = 0, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;You&nbsp;can&nbsp;use&nbsp;this&nbsp;setting&nbsp;to&nbsp;force&nbsp;a&nbsp;web&nbsp;page&nbsp;to&nbsp;refresh&nbsp;at&nbsp;regular&nbsp;intervals.&nbsp;This&nbsp;is&nbsp;useful&nbsp;for&nbsp;<br>
web&nbsp;pages&nbsp;that&nbsp;are&nbsp;not&nbsp;able&nbsp;to&nbsp;refresh&nbsp;themselves.&nbsp;It&nbsp;is&nbsp;not&nbsp;recommended&nbsp;to&nbsp;set&nbsp;a&nbsp;refresh&nbsp;<br>
interval&nbsp;with&nbsp;the&nbsp;interactive&nbsp;mode.<br>
Usage:&nbsp;Integer&nbsp;(0..1440),&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN,&nbsp;INTEGRATOR</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_standby_signage_url"><strong>set_standby_signage_url</strong></a>(self, url: str, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;Set&nbsp;the&nbsp;URL&nbsp;of&nbsp;the&nbsp;web&nbsp;page&nbsp;you&nbsp;want&nbsp;to&nbsp;display&nbsp;on&nbsp;the&nbsp;screen&nbsp;(digital&nbsp;signage).&nbsp;If&nbsp;the&nbsp;length&nbsp;<br>
of&nbsp;the&nbsp;URL&nbsp;is&nbsp;0,&nbsp;the&nbsp;device&nbsp;retains&nbsp;normal&nbsp;half-wake&nbsp;mode.&nbsp;If&nbsp;the&nbsp;URL&nbsp;fails,&nbsp;the&nbsp;device&nbsp;retains&nbsp;<br>
normal&nbsp;half-wake&nbsp;mode&nbsp;and&nbsp;a&nbsp;diagnostics&nbsp;message&nbsp;is&nbsp;issued.<br>
Usage:&nbsp;string&nbsp;of&nbsp;valid&nbsp;url,&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN,&nbsp;INTEGRATOR</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_standby_wakeup_action"><strong>set_standby_wakeup_action</strong></a>(self, camera_pos: str, output_debug: bool = False)</dt><dd><tt>Define&nbsp;the&nbsp;camera&nbsp;position&nbsp;when&nbsp;leaving&nbsp;standby&nbsp;mode<br>
Usage:None/RestoreCameraPosition/DefaultCameraPosition,&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN,&nbsp;INTEGRATOR,&nbsp;USER</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_standby_wakeup_motion_detection"><strong>set_standby_wakeup_motion_detection</strong></a>(self, mode: str, output_debug: bool = False)</dt><dd><tt>Automatic&nbsp;wake&nbsp;up&nbsp;on&nbsp;motion&nbsp;detection&nbsp;is&nbsp;a&nbsp;feature&nbsp;that&nbsp;allows&nbsp;the&nbsp;device&nbsp;to&nbsp;detect&nbsp;when&nbsp;<br>
people&nbsp;enter&nbsp;the&nbsp;room.&nbsp;The&nbsp;feature&nbsp;is&nbsp;based&nbsp;on&nbsp;ultrasound&nbsp;detection.<br>
Ultrasound&nbsp;signals&nbsp;for&nbsp;motion&nbsp;detection&nbsp;are&nbsp;not&nbsp;emitted&nbsp;when&nbsp;both&nbsp;this&nbsp;setting&nbsp;AND&nbsp;the&nbsp;<br>
RoomAnalytics&nbsp;PeoplePresenceDetector&nbsp;setting&nbsp;are&nbsp;switched&nbsp;Off.&nbsp;The&nbsp;Audio&nbsp;Ultrasound&nbsp;<br>
MaxVolume&nbsp;and&nbsp;Proximity&nbsp;Mode&nbsp;settings&nbsp;has&nbsp;no&nbsp;effect&nbsp;on&nbsp;motion&nbsp;detection<br>
Usage:&nbsp;Off/On&nbsp;,&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN,&nbsp;INTEGRATOR</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_system_unit_crash_report_url"><strong>set_system_unit_crash_report_url</strong></a>(self, url: str, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;If&nbsp;the&nbsp;device&nbsp;crashes,&nbsp;the&nbsp;device&nbsp;can&nbsp;automatically&nbsp;send&nbsp;logs&nbsp;to&nbsp;the&nbsp;Cisco&nbsp;Automatic&nbsp;Crash&nbsp;<br>
Report&nbsp;tool&nbsp;(ACR)&nbsp;for&nbsp;analyses.&nbsp;The&nbsp;ACR&nbsp;tool&nbsp;is&nbsp;for&nbsp;Cisco&nbsp;internal&nbsp;usage&nbsp;only&nbsp;and&nbsp;not&nbsp;available&nbsp;<br>
to&nbsp;customers<br>
Usage:&nbsp;String&nbsp;with&nbsp;valid&nbsp;url,&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_system_unit_crash_reporting"><strong>set_system_unit_crash_reporting</strong></a>(self, mode: str, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;If&nbsp;the&nbsp;device&nbsp;crashes,&nbsp;the&nbsp;device&nbsp;can&nbsp;automatically&nbsp;send&nbsp;logs&nbsp;to&nbsp;the&nbsp;Cisco&nbsp;Automatic&nbsp;Crash&nbsp;<br>
Report&nbsp;tool&nbsp;(ACR)&nbsp;for&nbsp;analyses.&nbsp;The&nbsp;ACR&nbsp;tool&nbsp;is&nbsp;for&nbsp;Cisco&nbsp;internal&nbsp;usage&nbsp;only&nbsp;and&nbsp;not&nbsp;available&nbsp;<br>
to&nbsp;customers<br>
Usage:&nbsp;Off/On&nbsp;,&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_system_unit_custom_id"><strong>set_system_unit_custom_id</strong></a>(self, sys_id: str, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;The&nbsp;SystemUnit&nbsp;CustomDeviceId&nbsp;provides&nbsp;a&nbsp;place&nbsp;for&nbsp;you&nbsp;to&nbsp;store&nbsp;custom&nbsp;information&nbsp;about&nbsp;a&nbsp;<br>
unit.&nbsp;This&nbsp;can&nbsp;be&nbsp;useful,&nbsp;for&nbsp;example,&nbsp;in&nbsp;aiding&nbsp;to&nbsp;track&nbsp;devices&nbsp;in&nbsp;a&nbsp;provisioning&nbsp;setup).<br>
Usage:&nbsp;String&nbsp;(0..255),&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN,&nbsp;INTEGRATOR</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_system_unit_name"><strong>set_system_unit_name</strong></a>(self, name: str, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;Define&nbsp;the&nbsp;device&nbsp;name.&nbsp;The&nbsp;device&nbsp;name&nbsp;will&nbsp;be&nbsp;sent&nbsp;as&nbsp;the&nbsp;hostname&nbsp;in&nbsp;a&nbsp;DHCP&nbsp;request&nbsp;and&nbsp;<br>
when&nbsp;the&nbsp;device&nbsp;is&nbsp;acting&nbsp;as&nbsp;an&nbsp;SNMP&nbsp;Agent<br>
Usage:&nbsp;String&nbsp;,Requires&nbsp;user&nbsp;role:&nbsp;ADMIN</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_time_format"><strong>set_time_format</strong></a>(self, time_format: int, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;Define&nbsp;the&nbsp;time&nbsp;format<br>
Usage:&nbsp;24/12,&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN,&nbsp;USER</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_time_zone"><strong>set_time_zone</strong></a>(self, zone: str, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;Define&nbsp;the&nbsp;time&nbsp;zone&nbsp;for&nbsp;the&nbsp;geographical&nbsp;location&nbsp;of&nbsp;the&nbsp;device.&nbsp;The&nbsp;information&nbsp;in&nbsp;the&nbsp;value&nbsp;<br>
space&nbsp;is&nbsp;from&nbsp;the&nbsp;tz&nbsp;database,&nbsp;also&nbsp;called&nbsp;the&nbsp;IANA&nbsp;Time&nbsp;Zone&nbsp;Database.<br>
Usage:&nbsp;Zone&nbsp;,&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN,&nbsp;INTEGRATOR,&nbsp;USER</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_touchpanel_remote_pairing"><strong>set_touchpanel_remote_pairing</strong></a>(self, mode: str, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;In&nbsp;order&nbsp;to&nbsp;use&nbsp;a&nbsp;touch&nbsp;controller&nbsp;(Cisco&nbsp;Webex&nbsp;Room&nbsp;Navigator&nbsp;or&nbsp;Cisco&nbsp;Touch&nbsp;10)&nbsp;as&nbsp;user&nbsp;<br>
interface&nbsp;for&nbsp;the&nbsp;video&nbsp;conferencing&nbsp;device,&nbsp;the&nbsp;touch&nbsp;controller&nbsp;must&nbsp;be&nbsp;paired&nbsp;to&nbsp;the&nbsp;device.&nbsp;<br>
When&nbsp;the&nbsp;touch&nbsp;controller&nbsp;is&nbsp;paired&nbsp;via&nbsp;the&nbsp;network&nbsp;(LAN),&nbsp;this&nbsp;is&nbsp;referred&nbsp;to&nbsp;as&nbsp;remote&nbsp;pairing.&nbsp;<br>
Remote&nbsp;pairing&nbsp;is&nbsp;allowed&nbsp;by&nbsp;default;&nbsp;you&nbsp;must&nbsp;switch&nbsp;this&nbsp;setting&nbsp;Off&nbsp;if&nbsp;you&nbsp;want&nbsp;to&nbsp;prevent&nbsp;<br>
remote&nbsp;pairing.<br>
Usage:&nbsp;On/Off,&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_ui_bookings_visibility_tree"><strong>set_ui_bookings_visibility_tree</strong></a>(self, mode: str, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;Sets&nbsp;the&nbsp;meeting&nbsp;details&nbsp;to&nbsp;private.&nbsp;“Schedule&nbsp;meeting”&nbsp;will&nbsp;be&nbsp;displayed&nbsp;as&nbsp;the&nbsp;title&nbsp;of&nbsp;the&nbsp;<br>
meeting.<br>
Usage:&nbsp;Auto/Hidden,&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN,&nbsp;INTEGRATOR,&nbsp;USER</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_ui_branding_awake_colors"><strong>set_ui_branding_awake_colors</strong></a>(self, mode: str, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;If&nbsp;the&nbsp;device&nbsp;is&nbsp;set&nbsp;up&nbsp;with&nbsp;branding&nbsp;customizations,&nbsp;this&nbsp;setting&nbsp;affects&nbsp;the&nbsp;colors&nbsp;of&nbsp;the&nbsp;<br>
logo&nbsp;that&nbsp;is&nbsp;shown&nbsp;when&nbsp;the&nbsp;device&nbsp;is&nbsp;awake.&nbsp;You&nbsp;can&nbsp;choose&nbsp;whether&nbsp;you&nbsp;want&nbsp;to&nbsp;show&nbsp;the&nbsp;<br>
logo&nbsp;in&nbsp;full&nbsp;color,&nbsp;or&nbsp;reduce&nbsp;the&nbsp;opacity&nbsp;of&nbsp;the&nbsp;logo&nbsp;so&nbsp;that&nbsp;it&nbsp;blends&nbsp;in&nbsp;more&nbsp;naturally&nbsp;with&nbsp;the&nbsp;<br>
background&nbsp;and&nbsp;other&nbsp;elements&nbsp;on&nbsp;the&nbsp;screen.<br>
Usage:&nbsp;Auto/Native&nbsp;,&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN,&nbsp;INTEGRATOR</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_ui_contact_info_type"><strong>set_ui_contact_info_type</strong></a>(self, mode: str, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;Choose&nbsp;which&nbsp;type&nbsp;of&nbsp;contact&nbsp;information&nbsp;to&nbsp;show&nbsp;in&nbsp;the&nbsp;user&nbsp;interface<br>
Usage:&nbsp;&nbsp;Auto/DisplayName/E164Alias/H320Number/H323Id/IPv4/IPv6/None/SipUri/SystemName,&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_ui_features_call_end"><strong>set_ui_features_call_end</strong></a>(self, mode: str, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;Choose&nbsp;whether&nbsp;or&nbsp;not&nbsp;to&nbsp;remove&nbsp;the&nbsp;default&nbsp;End&nbsp;Call&nbsp;button&nbsp;from&nbsp;the&nbsp;user&nbsp;interface.&nbsp;The&nbsp;<br>
setting&nbsp;removes&nbsp;only&nbsp;the&nbsp;button,&nbsp;not&nbsp;its&nbsp;functionality&nbsp;as&nbsp;such.<br>
Usage:&nbsp;&nbsp;Auto/Hidden,&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN,&nbsp;INTEGRATOR</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_ui_features_call_keypad"><strong>set_ui_features_call_keypad</strong></a>(self, mode: str, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;Choose&nbsp;whether&nbsp;or&nbsp;not&nbsp;to&nbsp;remove&nbsp;the&nbsp;default&nbsp;in-call&nbsp;Keypad&nbsp;button&nbsp;from&nbsp;the&nbsp;user&nbsp;interface.&nbsp;<br>
This&nbsp;button&nbsp;opens&nbsp;a&nbsp;keypad,&nbsp;which&nbsp;for&nbsp;example&nbsp;can&nbsp;be&nbsp;used&nbsp;for&nbsp;DTMF&nbsp;input.<br>
Usage:&nbsp;&nbsp;Auto/Hidden&nbsp;,Requires&nbsp;user&nbsp;role:&nbsp;ADMIN,&nbsp;INTEGRATOR</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_ui_features_call_midcall_controls"><strong>set_ui_features_call_midcall_controls</strong></a>(self, mode: str = 'Auto', output_debug: bool = False)</dt><dd><tt>Description:&nbsp;Choose&nbsp;whether&nbsp;or&nbsp;not&nbsp;to&nbsp;remove&nbsp;the&nbsp;default&nbsp;Hold,&nbsp;Transfer,&nbsp;and&nbsp;Resume&nbsp;in-call&nbsp;buttons&nbsp;from&nbsp;<br>
the&nbsp;user&nbsp;interface.&nbsp;The&nbsp;setting&nbsp;removes&nbsp;only&nbsp;the&nbsp;buttons,&nbsp;not&nbsp;their&nbsp;functionality&nbsp;as&nbsp;such.<br>
Usage:&nbsp;Auto/Hidden&nbsp;,Requires&nbsp;user&nbsp;role:&nbsp;ADMIN,&nbsp;INTEGRATOR</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_ui_features_call_musicmode"><strong>set_ui_features_call_musicmode</strong></a>(self, mode: str = 'Hidden', output_debug: bool = False)</dt><dd><tt>Description:&nbsp;Choose&nbsp;whether&nbsp;or&nbsp;not&nbsp;to&nbsp;show&nbsp;the&nbsp;toggle&nbsp;button&nbsp;for&nbsp;Music&nbsp;Mode&nbsp;in&nbsp;the&nbsp;user&nbsp;interface<br>
Usage:&nbsp;Auto/Hidden&nbsp;,Requires&nbsp;user&nbsp;role:&nbsp;ADMIN,&nbsp;INTEGRATOR</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_ui_features_call_start"><strong>set_ui_features_call_start</strong></a>(self, mode: str = 'Auto', output_debug: bool = False)</dt><dd><tt>Description:&nbsp;Choose&nbsp;whether&nbsp;or&nbsp;not&nbsp;to&nbsp;remove&nbsp;the&nbsp;default&nbsp;Call&nbsp;button&nbsp;(including&nbsp;the&nbsp;directory,&nbsp;favorites,&nbsp;and&nbsp;<br>
recent&nbsp;calls&nbsp;lists)&nbsp;and&nbsp;the&nbsp;default&nbsp;in-call&nbsp;Add&nbsp;participant&nbsp;button&nbsp;from&nbsp;the&nbsp;user&nbsp;interface.&nbsp;The&nbsp;<br>
setting&nbsp;removes&nbsp;only&nbsp;the&nbsp;buttons,&nbsp;not&nbsp;their&nbsp;functionality&nbsp;as&nbsp;such.<br>
Usage:&nbsp;Auto/Hidden&nbsp;,&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN,&nbsp;INTEGRATOR</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_ui_features_hide_all"><strong>set_ui_features_hide_all</strong></a>(self, mode: bool = False, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;Choose&nbsp;whether&nbsp;or&nbsp;not&nbsp;to&nbsp;remove&nbsp;all&nbsp;default&nbsp;buttons&nbsp;from&nbsp;the&nbsp;user&nbsp;interface.&nbsp;The&nbsp;setting&nbsp;<br>
removes&nbsp;only&nbsp;the&nbsp;buttons,&nbsp;not&nbsp;their&nbsp;functionality&nbsp;as&nbsp;such.<br>
Usage:&nbsp;False/True,&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN,&nbsp;INTEGRATOR</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_ui_features_join_webex"><strong>set_ui_features_join_webex</strong></a>(self, mode: str = 'Auto', output_debug: bool = False)</dt><dd><tt>Description:&nbsp;Choose&nbsp;whether&nbsp;or&nbsp;not&nbsp;to&nbsp;remove&nbsp;the&nbsp;default&nbsp;Join&nbsp;Webex&nbsp;button&nbsp;from&nbsp;the&nbsp;user&nbsp;interface.&nbsp;<br>
The&nbsp;button&nbsp;allows&nbsp;users&nbsp;to&nbsp;dial&nbsp;into&nbsp;a&nbsp;Webex&nbsp;meeting&nbsp;using&nbsp;just&nbsp;the&nbsp;Webex&nbsp;meeting&nbsp;number,&nbsp;no&nbsp;<br>
domain&nbsp;is&nbsp;required.&nbsp;However,&nbsp;for&nbsp;this&nbsp;to&nbsp;work,&nbsp;you&nbsp;must&nbsp;set&nbsp;up&nbsp;the&nbsp;infrastructure&nbsp;to&nbsp;allow&nbsp;calls&nbsp;to&nbsp;<br>
be&nbsp;routed&nbsp;to&nbsp;*@webex.com"<br>
Usage:&nbsp;Auto/Hidden&nbsp;,&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN,&nbsp;INTEGRATOR</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_ui_features_sahre_start"><strong>set_ui_features_sahre_start</strong></a>(self, mode: str = 'Auto', output_debug: bool = False)</dt><dd><tt>Description:&nbsp;Choose&nbsp;whether&nbsp;or&nbsp;not&nbsp;to&nbsp;remove&nbsp;the&nbsp;default&nbsp;buttons&nbsp;and&nbsp;other&nbsp;UI&nbsp;elements&nbsp;for&nbsp;sharing&nbsp;and&nbsp;<br>
previewing&nbsp;content,&nbsp;both&nbsp;in&nbsp;call&nbsp;and&nbsp;out&nbsp;of&nbsp;call,&nbsp;from&nbsp;the&nbsp;user&nbsp;interface.&nbsp;The&nbsp;setting&nbsp;removes&nbsp;<br>
only&nbsp;the&nbsp;buttons&nbsp;and&nbsp;UI&nbsp;elements,&nbsp;not&nbsp;their&nbsp;functionality&nbsp;as&nbsp;such.&nbsp;You&nbsp;can&nbsp;still&nbsp;share&nbsp;content&nbsp;<br>
using&nbsp;Cisco&nbsp;Proximity&nbsp;or&nbsp;Cisco&nbsp;Webex&nbsp;apps.<br>
Usage:&nbsp;Auto/Hidden&nbsp;,&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN,&nbsp;INTEGRATOR</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_ui_ket_tones_mode"><strong>set_ui_ket_tones_mode</strong></a>(self, mode: str, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;You&nbsp;can&nbsp;configure&nbsp;the&nbsp;device&nbsp;to&nbsp;make&nbsp;a&nbsp;keyboard&nbsp;click&nbsp;sound&nbsp;effect&nbsp;(key&nbsp;tone)&nbsp;when&nbsp;typing&nbsp;text&nbsp;<br>
or&nbsp;numbers.<br>
Usage:&nbsp;Off/On&nbsp;,&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN,&nbsp;USER.</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_ui_language"><strong>set_ui_language</strong></a>(self, language: str = 'English', output_debug: bool = False)</dt><dd><tt>Description:&nbsp;Select&nbsp;the&nbsp;language&nbsp;to&nbsp;be&nbsp;used&nbsp;in&nbsp;the&nbsp;user&nbsp;interface.&nbsp;If&nbsp;the&nbsp;language&nbsp;is&nbsp;not&nbsp;supported,&nbsp;the&nbsp;<br>
default&nbsp;language&nbsp;(English)&nbsp;will&nbsp;be&nbsp;used<br>
Usage:&nbsp;Language&nbsp;as&nbsp;string&nbsp;,&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN,&nbsp;USER</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_ui_osd_mode"><strong>set_ui_osd_mode</strong></a>(self, mode: str, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;You&nbsp;can&nbsp;configure&nbsp;a&nbsp;device&nbsp;to&nbsp;output&nbsp;a&nbsp;clean&nbsp;video&nbsp;stream.&nbsp;This&nbsp;is&nbsp;referred&nbsp;to&nbsp;as&nbsp;broadcast&nbsp;<br>
mode.&nbsp;In&nbsp;this&nbsp;mode&nbsp;the&nbsp;indicators,&nbsp;notifications,&nbsp;and&nbsp;controls&nbsp;are&nbsp;removed.&nbsp;This&nbsp;mode&nbsp;is&nbsp;primarily&nbsp;for&nbsp;broadcasting&nbsp;and&nbsp;recording&nbsp;services&nbsp;where&nbsp;you&nbsp;only&nbsp;want&nbsp;to&nbsp;pass&nbsp;on&nbsp;the&nbsp;video&nbsp;to&nbsp;your&nbsp;<br>
viewers<br>
Usage:&nbsp;Auto/Unobstructed&nbsp;,&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_ui_settings_menu_visibility"><strong>set_ui_settings_menu_visibility</strong></a>(self, mode: str = 'Auto', output_debug: bool = False)</dt><dd><tt>Description:&nbsp;Choose&nbsp;whether&nbsp;or&nbsp;not&nbsp;to&nbsp;show&nbsp;the&nbsp;device&nbsp;name&nbsp;(or&nbsp;contact&nbsp;information)&nbsp;and&nbsp;the&nbsp;associated&nbsp;<br>
drop&nbsp;down&nbsp;menu&nbsp;and&nbsp;Settings&nbsp;panel&nbsp;on&nbsp;the&nbsp;user&nbsp;interface.<br>
Usage:&nbsp;Auto/Hidden&nbsp;,&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_ui_soundeffects_mode"><strong>set_ui_soundeffects_mode</strong></a>(self, mode: str = 'On', output_debug: bool = False)</dt><dd><tt>Description:&nbsp;You&nbsp;can&nbsp;configure&nbsp;the&nbsp;device&nbsp;to&nbsp;make&nbsp;a&nbsp;sound&nbsp;effect,&nbsp;e.g.&nbsp;when&nbsp;someone&nbsp;connects&nbsp;a&nbsp;laptop&nbsp;or&nbsp;<br>
mobile&nbsp;through&nbsp;Proximity.<br>
The&nbsp;keyboard&nbsp;click&nbsp;sound&nbsp;effect&nbsp;when&nbsp;typing&nbsp;text&nbsp;is&nbsp;not&nbsp;affected&nbsp;by&nbsp;this&nbsp;setting&nbsp;(refer&nbsp;to&nbsp;the&nbsp;<br>
UserInterface&nbsp;Keytones&nbsp;Mode&nbsp;setting).<br>
Usage:&nbsp;Off/On&nbsp;,&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN,&nbsp;USER</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_ui_webex_assistance"><strong>set_ui_webex_assistance</strong></a>(self, mode: str, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;Webex&nbsp;Assistant&nbsp;allows&nbsp;you&nbsp;to&nbsp;control&nbsp;the&nbsp;device&nbsp;by&nbsp;using&nbsp;voice&nbsp;commands.&nbsp;Webex&nbsp;Assistant&nbsp;<br>
is&nbsp;a&nbsp;cloud&nbsp;service,&nbsp;so&nbsp;the&nbsp;device&nbsp;must&nbsp;either&nbsp;be&nbsp;registered&nbsp;to&nbsp;the&nbsp;Webex&nbsp;cloud&nbsp;service&nbsp;or&nbsp;registered&nbsp;to&nbsp;an&nbsp;on-premises&nbsp;service&nbsp;and&nbsp;linked&nbsp;to&nbsp;Webex&nbsp;Edge&nbsp;for&nbsp;Devices.&nbsp;<br>
Use&nbsp;this&nbsp;setting&nbsp;to&nbsp;enable&nbsp;or&nbsp;disable&nbsp;the&nbsp;Webex&nbsp;Assistant&nbsp;on&nbsp;the&nbsp;device<br>
Usage:&nbsp;&nbsp;Off/On&nbsp;,Requires&nbsp;user&nbsp;role:&nbsp;ADMIN</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_ui_whiteboard_actiity_indicators"><strong>set_ui_whiteboard_actiity_indicators</strong></a>(self, mode: str = 'On', output_debug: bool = False)</dt><dd><tt>Description:&nbsp;Activity&nbsp;indicators&nbsp;let&nbsp;you&nbsp;see&nbsp;who&nbsp;is&nbsp;drawing&nbsp;and&nbsp;annotating&nbsp;in&nbsp;a&nbsp;call.<br>
The&nbsp;avatars&nbsp;of&nbsp;the&nbsp;participants&nbsp;or&nbsp;the&nbsp;initials&nbsp;of&nbsp;the&nbsp;device&nbsp;are&nbsp;displayed&nbsp;when&nbsp;someone&nbsp;is&nbsp;interacting&nbsp;with&nbsp;the&nbsp;whiteboard,&nbsp;so&nbsp;you&nbsp;can&nbsp;follow&nbsp;who&nbsp;is&nbsp;drawing&nbsp;or&nbsp;annotating.<br>
Applies&nbsp;only&nbsp;to&nbsp;cloud-registered&nbsp;devices.<br>
Usage:&nbsp;Off/On&nbsp;,&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_video_default_source"><strong>set_video_default_source</strong></a>(self, default_source: int = 1, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;Define&nbsp;the&nbsp;default&nbsp;input&nbsp;source&nbsp;for&nbsp;main&nbsp;video&nbsp;in&nbsp;calls.&nbsp;The&nbsp;main&nbsp;video&nbsp;is&nbsp;played&nbsp;on&nbsp;this&nbsp;<br>
source&nbsp;when&nbsp;you&nbsp;switch&nbsp;on&nbsp;or&nbsp;restart&nbsp;the&nbsp;video&nbsp;conferencing&nbsp;device.&nbsp;Use&nbsp;the&nbsp;Video&nbsp;Input&nbsp;<br>
SetMainVideoSource&nbsp;command&nbsp;to&nbsp;change&nbsp;to&nbsp;another&nbsp;source&nbsp;while&nbsp;the&nbsp;device&nbsp;is&nbsp;running.<br>
Usage:&nbsp;1/2/3/4/5/6&nbsp;[&nbsp;CodecPro&nbsp;]&nbsp;,&nbsp;1/2/3/4&nbsp;[&nbsp;Room70G2&nbsp;&nbsp;RoomPanorama/Room70Panorama&nbsp;]&nbsp;,&nbsp;&nbsp;[&nbsp;RoomKitMini&nbsp;&nbsp;Boards&nbsp;],1/2/3&nbsp;[&nbsp;RoomKit&nbsp;&nbsp;CodecPlus&nbsp;&nbsp;Room55&nbsp;&nbsp;Room70/Room55D&nbsp;&nbsp;DeskPro/DeskLE&nbsp;]&nbsp;,&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN,&nbsp;USER</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_video_presentation_priority"><strong>set_video_presentation_priority</strong></a>(self, priority: str, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;Specify&nbsp;how&nbsp;to&nbsp;distribute&nbsp;the&nbsp;bandwidth&nbsp;between&nbsp;the&nbsp;presentation&nbsp;channel&nbsp;and&nbsp;the&nbsp;main&nbsp;video&nbsp;<br>
channel.<br>
Usage:&nbsp;Equal/High/Low&nbsp;[&nbsp;RoomKit&nbsp;&nbsp;RoomKitMini&nbsp;&nbsp;CodecPlus&nbsp;&nbsp;CodecPro&nbsp;&nbsp;Room55&nbsp;&nbsp;Room70/Room55D&nbsp;&nbsp;Room70G2&nbsp;&nbsp;DeskPro/DeskLE&nbsp;&nbsp;Boards&nbsp;]&nbsp;,&nbsp;Equal&nbsp;[&nbsp;RoomPanorama/Room70Panorama&nbsp;],&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_video_selfview_oncall_duration"><strong>set_video_selfview_oncall_duration</strong></a>(self, duration: int, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;This&nbsp;setting&nbsp;only&nbsp;has&nbsp;an&nbsp;effect&nbsp;when&nbsp;the&nbsp;Video&nbsp;Selfview&nbsp;OnCall&nbsp;Mode&nbsp;setting&nbsp;is&nbsp;switched&nbsp;On.&nbsp;In&nbsp;<br>
this&nbsp;case,&nbsp;the&nbsp;number&nbsp;of&nbsp;seconds&nbsp;set&nbsp;here&nbsp;determines&nbsp;for&nbsp;how&nbsp;long&nbsp;self-view&nbsp;is&nbsp;shown&nbsp;before&nbsp;it&nbsp;<br>
is&nbsp;automatically&nbsp;switched&nbsp;off.<br>
Usage:&nbsp;Integer&nbsp;(1..60)&nbsp;,&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN,&nbsp;INTEGRATOR</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_video_selfview_oncall_mode"><strong>set_video_selfview_oncall_mode</strong></a>(self, mode: str, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;This&nbsp;setting&nbsp;is&nbsp;used&nbsp;to&nbsp;switch&nbsp;on&nbsp;self-view&nbsp;for&nbsp;a&nbsp;short&nbsp;while&nbsp;when&nbsp;setting&nbsp;up&nbsp;a&nbsp;call.&nbsp;The&nbsp;Video&nbsp;<br>
Selfview&nbsp;OnCall&nbsp;Duration&nbsp;setting&nbsp;determines&nbsp;for&nbsp;how&nbsp;long&nbsp;it&nbsp;remains&nbsp;on.&nbsp;This&nbsp;applies&nbsp;when&nbsp;self&nbsp;view&nbsp;in&nbsp;general&nbsp;is&nbsp;switched&nbsp;off.<br>
Usage:&nbsp;Off/On,&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN,&nbsp;INTEGRATOR</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_vlan_voice_id"><strong>set_vlan_voice_id</strong></a>(self, vlan_id: int = 1, output_debug=False)</dt><dd><tt>Description:&nbsp;Define&nbsp;the&nbsp;VLAN&nbsp;voice&nbsp;ID.&nbsp;This&nbsp;setting&nbsp;will&nbsp;only&nbsp;take&nbsp;effect&nbsp;if&nbsp;Network&nbsp;VLAN&nbsp;Voice&nbsp;Mode&nbsp;is&nbsp;set&nbsp;<br>
to&nbsp;Manual.<br>
Usage:&nbsp;Integer&nbsp;(1..4094),&nbsp;a&nbsp;vlaid&nbsp;VLAN&nbsp;id,&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN,&nbsp;USER</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_vlan_voice_mode"><strong>set_vlan_voice_mode</strong></a>(self, mode: str = 'Auto', output_debug: bool = False)</dt><dd><tt>Description:&nbsp;Define&nbsp;the&nbsp;VLAN&nbsp;voice&nbsp;mode.&nbsp;The&nbsp;VLAN&nbsp;Voice&nbsp;Mode&nbsp;will&nbsp;be&nbsp;set&nbsp;to&nbsp;Auto&nbsp;automatically&nbsp;if&nbsp;you&nbsp;<br>
have&nbsp;Cisco&nbsp;UCM&nbsp;(Cisco&nbsp;Unified&nbsp;Communications&nbsp;Manager)&nbsp;as&nbsp;provisioning&nbsp;infrastructure.&nbsp;Note&nbsp;<br>
that&nbsp;Auto&nbsp;mode&nbsp;will&nbsp;NOT&nbsp;work&nbsp;if&nbsp;the&nbsp;NetworkServices&nbsp;CDP&nbsp;Mode&nbsp;setting&nbsp;is&nbsp;Off.<br>
Usage:&nbsp;Auto/Manual/Off&nbsp;,&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN,&nbsp;USER<br>
Auto:&nbsp;The&nbsp;Cisco&nbsp;Discovery&nbsp;Protocol&nbsp;(CDP),&nbsp;if&nbsp;available,&nbsp;assigns&nbsp;an&nbsp;id&nbsp;to&nbsp;the&nbsp;voice&nbsp;VLAN.&nbsp;If&nbsp;CDP&nbsp;is&nbsp;not&nbsp;available,&nbsp;VLAN&nbsp;is&nbsp;not&nbsp;enabled.&nbsp;<br>
Manual:&nbsp;The&nbsp;VLAN&nbsp;ID&nbsp;is&nbsp;set&nbsp;manually&nbsp;using&nbsp;the&nbsp;Network&nbsp;VLAN&nbsp;Voice&nbsp;VlanId&nbsp;setting.&nbsp;If&nbsp;CDP&nbsp;is&nbsp;available,&nbsp;the&nbsp;manually&nbsp;set&nbsp;value&nbsp;will&nbsp;be&nbsp;overruled&nbsp;by&nbsp;the&nbsp;value&nbsp;assigned&nbsp;by&nbsp;CDP.<br>
Off:&nbsp;VLAN&nbsp;is&nbsp;not&nbsp;enabled.</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_voice_control_wakeword_mode"><strong>set_voice_control_wakeword_mode</strong></a>(self, mode: str, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;Use&nbsp;this&nbsp;setting&nbsp;to&nbsp;enable&nbsp;or&nbsp;disable&nbsp;the&nbsp;wakeword&nbsp;(e.g.,&nbsp;"Ok&nbsp;Webex")&nbsp;that&nbsp;is&nbsp;used&nbsp;by&nbsp;the&nbsp;<br>
Webex&nbsp;Assistant.&nbsp;The&nbsp;Webex&nbsp;Assistant&nbsp;allows&nbsp;you&nbsp;to&nbsp;use&nbsp;the&nbsp;device&nbsp;hands&nbsp;free,&nbsp;and&nbsp;by&nbsp;using&nbsp;<br>
the&nbsp;wakeword&nbsp;you&nbsp;can&nbsp;initiate&nbsp;tasks,&nbsp;such&nbsp;as&nbsp;placing&nbsp;a&nbsp;call&nbsp;and&nbsp;starting&nbsp;a&nbsp;presentation.<br>
Use&nbsp;the&nbsp;UserInterface&nbsp;Assistant&nbsp;Mode&nbsp;setting&nbsp;to&nbsp;switch&nbsp;on&nbsp;the&nbsp;Webex&nbsp;Assistant.<br>
Usage:&nbsp;Off/On&nbsp;,&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN,&nbsp;INTEGRATOR</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-set_wifi_allowed"><strong>set_wifi_allowed</strong></a>(self, allow: str, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;Devices&nbsp;that&nbsp;have&nbsp;a&nbsp;built-in&nbsp;Wi-Fi&nbsp;adapter,&nbsp;can&nbsp;connect&nbsp;to&nbsp;the&nbsp;network&nbsp;either&nbsp;via&nbsp;Ethernet&nbsp;or&nbsp;<br>
Wi-Fi.&nbsp;Both&nbsp;Ethernet&nbsp;and&nbsp;Wi-Fi&nbsp;are&nbsp;allowed&nbsp;by&nbsp;default,&nbsp;and&nbsp;the&nbsp;user&nbsp;can&nbsp;choose&nbsp;which&nbsp;one&nbsp;to&nbsp;<br>
use&nbsp;from&nbsp;the&nbsp;user&nbsp;interface.&nbsp;With&nbsp;this&nbsp;setting,&nbsp;the&nbsp;administrator&nbsp;can&nbsp;disable&nbsp;Wi-Fi&nbsp;configuration,&nbsp;<br>
so&nbsp;that&nbsp;it&nbsp;cannot&nbsp;be&nbsp;set&nbsp;up&nbsp;from&nbsp;the&nbsp;user&nbsp;interface.&nbsp;<br>
The&nbsp;devices&nbsp;support&nbsp;the&nbsp;following&nbsp;standards:&nbsp;IEEE&nbsp;802.11a,&nbsp;IEEE&nbsp;802.11b,&nbsp;IEEE&nbsp;802.11g,&nbsp;IEEE&nbsp;<br>
802.11n,&nbsp;and&nbsp;IEEE&nbsp;802.11ac.&nbsp;The&nbsp;device&nbsp;supports&nbsp;the&nbsp;following&nbsp;security&nbsp;protocols:&nbsp;WPA-PSK&nbsp;<br>
(AES),&nbsp;WPA2-PSK&nbsp;(AES),&nbsp;EAP-TLS,&nbsp;EAP-TTLS,&nbsp;EAP-FAST,&nbsp;PEAP,&nbsp;EAP-MSCHAPv2,&nbsp;EAP-GTC,&nbsp;<br>
and&nbsp;open&nbsp;networks&nbsp;(not&nbsp;secured).<br>
If&nbsp;the&nbsp;PID&nbsp;(Product&nbsp;ID),&nbsp;found&nbsp;on&nbsp;the&nbsp;rating&nbsp;label&nbsp;at&nbsp;the&nbsp;rear&nbsp;of&nbsp;the&nbsp;device,&nbsp;contains&nbsp;the&nbsp;letters&nbsp;NR&nbsp;<br>
(No&nbsp;Radio)&nbsp;the&nbsp;device&nbsp;does&nbsp;not&nbsp;support&nbsp;Wi-F<br>
Usage:&nbsp;True,&nbsp;False,&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN,&nbsp;USER</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-sip_min_tls_version"><strong>sip_min_tls_version</strong></a>(self, tls_version: str = 'TLSv1.0', output_debug: bool = False)</dt><dd><tt>Description:&nbsp;Set&nbsp;the&nbsp;lowest&nbsp;version&nbsp;of&nbsp;the&nbsp;TLS&nbsp;(Transport&nbsp;Layer&nbsp;Security)&nbsp;protocol&nbsp;that&nbsp;is&nbsp;allowed&nbsp;for&nbsp;SIP.<br>
Usage:&nbsp;TLSv1.0/TLSv1.1/TLSv1.2&nbsp;,&nbsp;Requires&nbsp;user&nbsp;role:&nbsp;ADMIN</tt></dd></dl>

<dl><dt><a name="Cisco_RoomOS-test_call"><strong>test_call</strong></a>(self, extension: str, duration: int = 30, output_debug: bool = False)</dt><dd><tt>Description:&nbsp;Test&nbsp;calls&nbsp;automatically&nbsp;for&nbsp;desired&nbsp;duration&nbsp;to&nbsp;termintae&nbsp;automatically.<br>
Usage:&nbsp;provide&nbsp;the&nbsp;remote&nbsp;destination&nbsp;extension/uri:&nbsp;extension&nbsp;,&nbsp;call&nbsp;duration&nbsp;&nbsp;to&nbsp;be&nbsp;tested&nbsp;is&nbsp;set&nbsp;at&nbsp;30&nbsp;seconds&nbsp;by&nbsp;default,&nbsp;can&nbsp;be&nbsp;changed.&nbsp;Note&nbsp;that&nbsp;the&nbsp;call&nbsp;either&nbsp;must&nbsp;be&nbsp;received&nbsp;or&nbsp;set&nbsp;to&nbsp;auto&nbsp;answer&nbsp;on&nbsp;remote&nbsp;device.</tt></dd></dl>

<hr>
Static methods defined here:<br>
<dl><dt><a name="Cisco_RoomOS-all_methods"><strong>all_methods</strong></a>()</dt></dl>

<hr>
Data descriptors defined here:<br>
<dl><dt><strong>__dict__</strong></dt>
<dd><tt>dictionary&nbsp;for&nbsp;instance&nbsp;variables&nbsp;(if&nbsp;defined)</tt></dd>
</dl>
<dl><dt><strong>__weakref__</strong></dt>
<dd><tt>list&nbsp;of&nbsp;weak&nbsp;references&nbsp;to&nbsp;the&nbsp;object&nbsp;(if&nbsp;defined)</tt></dd>
</dl>
</td></tr></table></td></tr></table>
</body></html>