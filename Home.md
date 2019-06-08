# Welcome to the RSSI_Localisation_M3_Average wiki!

// Done in anchor_received file
Every value from anchor is taken and averaged after 5 values, corresponding radius of the target with respect to the anchor is calculated using the A(P at 1m)(Known) and n(Known).

                        ## r = 10^((A - Preceived)/10*n);              // Done in anchor_received file
// Done in TAG_File
When at least three anchors data is received the target location is calculated using the intersection formula for three circles.   
 
// Flow
1. Serial port setup
2. Getting tag and anchor from tag.csv and anchor.csv respectively.
3. Tag array and anchor array formed
4. When a packet received, if CRC and header check passes the corresponding index of tag is calculated and it's index is called to add anchor data.
5. If failed the packet is dropped.
6. Steps 2-5 are repeated till the 5 values for at least three nodes is not received.
7. After getting the data the intersection is calculated and displayed using the circle in green.
8. Return to step 2.
##  NOTE:- The next value is updates when 5 more values from any of the node is received.