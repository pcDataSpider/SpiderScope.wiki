# Communication Protocol

The Data Spider modules communicate with the controller device, also known as the **host device** via a 2 way serial communication USB link. The two devices communicate using individual packets of data. The basic structure of the packets is outlined in the next section. Due to noise it is possible for a packet to be lost. Checksums are used to detect corrupt packets. Each packet is given a sequential ID number to detect packets that never arrive at all. These ID codes can be reused after a time, allowing for a single byte to represent there codes. 

Due to differences in operating systems, getting an accurate system time across platforms is difficult. Instead of relying on the host device for precise timing, the CPU clock on the Data Spider module is used instead. Various data is accompanied by a timestamp, which is the exact clock time on the device. This is counted in clock cycles. The Propellor chip uses a 32 bit system clock, and runs at 80Mhz. With this information, the host device can reconstruct the exact time certain evendt happened on the Data Spider modelu, such as a digital input chage, or the exact time certain data was recorded. The device contiuosly sends out a sync packet to update the host of the current system time, allowing the host to keep track of clock rollovers and maintain an accurate account of time.

To trigger certain actions from the device, the host sends certain packets to the device. these control packets are how the Data Spider modules are operated. A list of control packets sent and recieved by the host device is listed on the [[Commands]] page.

## Packet Structure

The following section defines the new packet structure. Each packet will start with the delimiter of the previous packet, followed by one byte for error detection codes (this byte is the checksum of the data contained in the packet). The rest of the packet contains data, defined for different data types. After all data has been transmitted, the packet is terminated with the packet-delimiter character.

####example packet in hexadecimal:

XXXXXXXXX

|Packet data|Packet delimiter|Checksum of packet data|
|---|---|---|
||1 byte|1 byte|

The “packet data” can be either a “Stream Packet”, used to transmit data, or a “Control Packet”, used to transmit commands or other non-time-critical information. The first bit of the packet data is used to identify whether it is a Stream Packet or a Control Packet. The structure of the packet data is explained below.

###Stream Packets

Stream Packets are used to transmit data such as the ADC data. They are structured according to the following rules. The first bit, used to identify a Stream Packet, is set to 1. The next 3 bits contain the stream ID, which identifies the source of the data (i.e., the channel number from the ADC, such CH-0 or CH-1). The next  4 bits are available to be used as stream data (reserved for future use, not used for the moment). Any bytes after, are defined by the  streamed data protocol.

ADC data will use the next 64 bits after the stream ID to encode the timestamp and the sample rate, in that specific order. After that, every 12 bits will contain a single ADC reading. The packet will be padded with zeros to fill the remaining bits so that the total length od the Stream Packet is a round number of bytes. After any sample rate change, the affected channels must empty their buffers and send the data in a new packet. No two sample values can exist inside a single packet if they have differing sample rates.

In the future, digital inputs may be modified to use streaming packets for projects with rapidly fluctuating digital inputs. For now they will continue to use control packets.

A typical Stream Packet is illustrated below.
[insert image]

####Example of stream packet:

An ADC stream packet, with a 10 data numbers (all data set to 250) from CH-3, and 1000 clock cycles between samples:

Binary:

01010010 1011 00000101110111100010001100000000 00000000000000000000001111101000 000011111010 000011111010 000011111010 000011111010 000011111010 000011111010 000011111010 000011111010 000011111010 000011111010 0000 

orange = checksum (82)

red = flag bit for data stream packet

blue = stream ID - ADC Channel Number

green = first 32 bits: time stamp, second group of 32 bits: rate (clock cycle between samples, in this case 1000)

purple = stream of 10 data points (all equal to 250)

brown: padding with “0” to get round number of bytes (in this case, 25 bytes)

### Control Packets

Control packets contain messages from the host to the PDAQ or from the PDAQ to the host, which are deemed to be not critically time sensitive. They contain information such as sample rates, and pin-state information on digital pins. The first bit (or Most Significant Bit - MSB) used to identify a Control Packet is set to 0.  The next group of 7 bits is the message ID number. This number identifies the type of message. The next 8 bits (next byte) is the packet number or identifier. This is an 8 bit counter that increases as each packet is sent. Sequential packets will have increasing packet numbers. The packet number counter only counts packets that are sent, so received packets will not alter the packet number counter.  Additional information is sent in multiples of 4 bytes. Every 4 bytes contains a parameter to the message, whose meaning is dependant on the message type. Since all information is a multiple of bytes, there is no need to “pad” the packet.

####Example of control message:

A “version” message, with a version number of ‘20’:

00000101 00000011 00000100 00000000 00000000 00000000 00010100

0x12 0x03 0x04 0x00 0x00 0x00 0x14

orange = checksum (inaccurate, not actually calculated)

red = flag bit for control packet

blue = message ID

green = packet number

purple = parameter data

###Error Handling

In the event of a bad control packet, the receiver will send a “Bad” message. Any future control packets are discarded, and the sender will resend messages starting from the last good message packet, identified by packet number in the “Bad” message. If there is no last good packet within the last two periods, then a  packet number of 0 is sent in the “Bad” message’s parameter. (not yet implemented: a "Bad" message is sent, that is all.)

If the bad packet is a stream packet, the packet will simply be discarded, and no “Bad” message will be sent. this event may be logged on the host device.

###Calculating Checksums

The current algorithm for calculating checksums is as follows:

