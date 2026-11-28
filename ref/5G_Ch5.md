Architecture Chapter 5 

2024-2025 

# **5G Architecture** 

- Introduction, 

- 5G Architecture Options, 

- 5G Core Network Architecture, 

- 5G RAN Architecture, 

- Network Slicing, 

- Summary, 

- References, 

2/49 

### **1. Introduction** 

The 5G network architecture was influenced by different factors. There was the preparation for cloud-based implementations, readiness to deal with larger data rates and lower  latencies than previous generations, enabling new services, as well as the need to interwork with Long-Term Evolution (LTE), especially in the first phase. All these factors  have impacted the 5G architecture. Besides the radio technology development, **a new  5G core network has also been defined** which allows new service elements in terms  of **local and global services** as well as the new concept of **flow-based quality of service** and support for **network slicing** and many other features enabling a more efficient **cloud-based implementation** when compared to the LTE core (EPC, Evolved Packet  Core). This chapter presents an overview of the different 5G architectures and then covers in more details the radio access network (RAN) architecture and interfaces as well  as the 5G Core (5GC) network with key elements and functionalities. This chapter concludes with the introduction of network slicing support in Release 15. 

### **2. 5G Architecture Options** 

Originally there were **eight architecture options** on the table in 3GPP discussions [1]  when all possible aggregation and core network combinations were considered, but as the work progressed the following two main architecture options emerged, with slight  difference in timing as discussed in Chapter 2. First in the finalization schedule was the  approach with LTE as the connection anchor and using the existing LTE core, with 5G  radio as the secondary cell (Architecture option 3). 

3/49 

Next to be completed was the standalone 5G radio with the new 5G core (architecture option 2). The options illustrated in  Figure 5.1 can be described as follows (in the order of finalization in 3GPP): 

- **Option 3 refers to the architecture option which uses LTE** as the anchor for the connection as well as connecting for via the existing EPC. 5G is only on the user plane  in the radio part, which is then used with dual connectivity with LTE. For routing  the user plane data, there exist further alternatives, creating different variants from  option 3, as described later. From the service point of view, only enhanced Mobile  Broadband (MBB) is available. 

- **Option 2 refers to architecture with 5G radio connected to the 5G core network.** This enables all new functionality brought by the 5G core, such as **Service-Based Architecture (SBA)** or **network slicing** as described later in this chapter. The Release 15 services offered include the **enhanced MBB** as well as **Ultra Reliable Low Latency Communication (URLLC)** , but cover also basic services such as voice over 5G. There is no need  to operate with LTE-5G dual connectivity in this architecture, and thus this is similar  for roll-out as LTE was originally (though 5G-5G dual connectivity was enabled in a later phase). Option 2 enables interworking with LTE (handovers/reselection to/from  LTE) as covered later in this chapter. 

4/49 

Standalone architecture with 5G-core (3GPP Solution 2) 

##### Non-standalone Solution 3x  with data split in 5G BTS 



<!-- Start of picture text -->
EPC<br>5GC<br>5G BTS LTE eNodeB 5G BTS<br>5G<br>Radio    Control Plane<br>User Plane<br><!-- End of picture text -->

## **Figure 5.1** Main architecture options for initial 5G roll-outs. 

5/49 

The **data routing** can be done in different ways depending where to split the user plane  between LTE and 5G. The different alternatives (option 3 variants) are as follows: 

- **Option 3 with Data split in the LTE eNB** . The user plane data received from the EPC  is divided by the LTE eNB between LTE radio and the 5G gNB (data over the X2  interface). This allows a single service (with bearer split) to be transmitted from both  the gNB and eNB and respectively received from both sides in the uplink. 

- **Option 3A with data split in the EPC** . This does not allow data rate aggregation for a  single service, but a single service is only serviced either by an LTE eNB or a 5G gNB.  In this case, the X2-interface is not used for user plane transmission. It can be anticipated that for some lowdata-rate service like VoLTE, this could be used while mobile  broadband would use one of the other solutions enabling data rate aggregation. 

- **Option 3X with data split in the 5G gNB** . Data received from the **EPC is divided by the  5G gNB between 5G radio and LTE eNB** (data over the X2 interface).This is usually  favored as it minimizes the investment on the LTE side since typically the LTE eNB  has not been dimensioned originally to handle such high data rates, including the  backhaul transmission part. Also, the latency is reduced if most of the packets go via  5G in any case (Figure 5.2). 

6/49 



<!-- Start of picture text -->
Option 3 with  Option 3a with  Option 3x with<br>data split  in LTE  data  split in  data  split in 5G<br>EPC<br>gNB<br>EPC EPC EPC<br>LTE eNB 5G gN B LTE eNB 5G gNB LTE eNB 5G gNB<br>Data<br>UE UE UE<br>Control<br><!-- End of picture text -->



<!-- Start of picture text -->
Option 3 with<br>data split  in LTE<br>eNB<br><!-- End of picture text -->

## **Figure 5.2** Different data split options for the option 3 family. 

7/49 

There exist also further **architecture options** which were finalized in June 2019,  addressing the additional dual connectivity options as follows. These are not foreseen  to be supported by the first phase UEs to be used with 5G network openings as these  are finalized only as part of “late drop” in Release 15: 

- **Option 4, with the 5G gNB being the connection anchor.** LTE connection is the secondary on the connection with the control plane going via the 5G gNB toward the  5G core network. This is suitable for the cases when there is sufficient coverage available for the 5G connection, either building a dense enough network or then using a  low enough frequency band for a 5G carrier (for at least one of the 5G carriers). This  option avoids the need to connect LTE eNB for the 5G core network 

- **Option 7, with the LTE eNB being the connection anchor.** Now the 5G connection is  the secondary on the connection with the control plane going via the LTE eNB toward  the 5G core network. This assumes that the LTE eNB is updated to allow connectivity  toward the 5G core network. This is suitable for the cases when the LTE coverage is  expected to be much better than the available 5G coverage, for example, when using  5G on mmW bands with a relatively small cell radius. 

- **Option 7X would then refer to  the case when the user plane from the 5G core is routed via the 5G gNB** (Figure 5.3). 8/49 

8/49 

**Non-standalone with 5G master  (3GPP option 4)** 

**Non-standalone with LTE master  (3GPP option 7x)** 



<!-- Start of picture text -->
5GC 5GC<br>LTE eNB 5G gNB LTE eNB 5G gNB<br>Control Plane<br>User Plane<br>UE UE<br><!-- End of picture text -->

**Figure 5.3** Further 3GPP architecture options part of Release 15 “Late drop.” 

9/49 

From the architectural point of view, the late drop of **Release 15 enables also the pure  5G–5G dual connectivity between two 5G gNBs** . There was interest expressed in this both from the standpoint of using mmW bands together with 5G on lower bands, as well  as of considering 5G with low band as the coverage band in dual connectivity with the 2.5 GHz or 3.5 GHz band as the capacity band. The 5G–5G dual connectivity is limited  in Release 15 to the synchronized case only, and is to be extended for the asynchronous  case part of 5G Phase 2 in Release 16, as covered in Chapter 15. 

### **5.3.    5G Core Network Architecture** 

In recent years, many **communication service providers (CSPs)** have been virtualizing  their EPC, changing the deployment from a series of dedicated physical appliances  (specific blade servers for each function), to virtualized network functions hosted  on general-purpose servers in the cloud. These virtualized core networks allow CSPs  to expand into new services, such as cellular Internet of Things (IoT) or to provide  enterprise-specific core services, or to refresh or expand legacy EPC networks. In  practice, this virtualization of EPC does not work well in multivendor deployments as  it was not built into the EPC specifications in the first place. 

10/49 

Therefore, support for **Network Function Virtualization and Software Defined Networking** was one of the first architecture requirements for the 5G core network. In  addition, it was equally important to require capability for the **5G core network to be  deployed in a cloud-native way** . Applications designed for the cloud must also follow  scaling design principles such as **splitting the control plane and the user plane** as well  as separating compute and storage resources, capabilities which were not built into the  EPC architecture. 

Separation of the control and user planes provides the ability to utilize **distributed edge cloud architectures** for bandwidth-intensive and latency-critical applications requiring  independent distribution of the user plane functions from that of the control plane functions. For example, for certain low-latency use cases it will be important to place user plane resources close to the access point where the user/device is attached, to reduce  end-to-end latency and the transport network load. 

**The 5G core network will further  enable users to be connected simultaneously to the edge and central cloud and move  between them.** 

11/49 

**The core network needs to support stateless network functions** where the compute  resource is decoupled from the storage resource. **Compute and storage separation** enables unlimited linear scalability and extreme resilience. 

In the 5G architecture, the  so-called **Unified Data Management (UDM)** will host subscriber data, session data,  policies, operational data, charging, and accounting data. It will also enable an open ecosystem for data exposure and analytics. 

Another major difference compared to EPC is that multi-access support is built in right from the beginning, enabling efficient use of different fixed and mobile network  assets to **provide accessindependent value-added services, maximized data rates,  increased reliability, and improved user experience.** 

These new  capabilities will further **enable building of end-to-end network slicing** , enabling public and private operators to address the needs of **<u>various verticals</u>** by dynamically adapting the network to their specific requirements. 

**Network slices can be isolated  from each other** in terms of connectivity and resource allocation, creating “virtual private service networks.” These can be configured in specific ways to achieve, for example,  low latency, or high reliability, or both, and new network slices can be introduced easily  via automation, thus enabling new business models that were not feasible with dedicated  physical networks. 

12/49 

- **The point-to-point architecture that has been used up to 4G still applies to some interfaces in 5G** . In the point-to-point model, different network functions are connected over standardized interfaces that allow for multivendor networks. This is well understood  both conceptually and operationally; it has served mobile operators for decades. In the  5G system architecture, interfaces between the user equipment (UE) and the core (N1), the access network and the core (N2 and N3), and the control and user plane (N4) will  still use a point-topoint architecture. 

- The resulting 5G Core Network Architecture (simplified) is depicted in Figure 5.4. The pointto-point architecture that has been used up to 4G still applies to some interfaces in 5G. In the point-to-point model, different network functions are connected over  standardized interfaces that allow for multivendor networks. 

- This is well understood  both conceptually and operationally; it has served mobile operators for decades. 

- In the **5G system architecture, interfaces between the user equipment (UE) and the core (N1), the access network and the core (N2 and N3), and the control and user plane (N4) will  still use a point-to-point architecture.** 

13/49 

## The resulting **5G Core Network Architecture** (simplified) is depicted in Figure 5.4. 



<!-- Start of picture text -->
UDSF<br>Nudsf<br>UDR<br>Nudr Compute  Storage<br>Separation<br>NSS NRF NEF UDM PCF AF<br>FNnssf Nnrf Nnef Nudm Npcf Naf Service Based<br>Nausf Nnwdaf Namf Nsmf Nsmsf<br>Architecture<br>AUSF NWD AMF SMF SMSF<br>AFN1 N2 N4 Control Plane –  User Plane<br>N3 N6 Separation<br>UE (R)A N UPF DN<br>UE N3IWF<br><!-- End of picture text -->

## **Figure 5.4** 5G core network architecture (simplified). 

**Access and Mobility Management Function (AMF),  session management (SM), Session Management Function (SMF), Short Message Service Function  (SMSF), Location Management Function (LMF), User Plane Function  (UPF) , Session and Service Continuity (SSC), Unified Data Repository (UDR),  Unstructured Data Storage Function (UDSF), Policy Control Function (PCF), Network Exposure Function (NEF), Location Management  Function (LMF), Non-3GPP InterWorking Function (N3IWF), Authentication Server  Function (AUSF),** 

14/49 

- Now, however, that with the transition to a cloud infrastructure and the need for greater service agility, **the point-to-point model is no longer the best option for all the  core network interfaces.** For CSPs that view 5G as an opportunity for transformative  change both in terms of functionality and cost per bit, a service-based interface instead  of point-to-point interfaces looks more attractive. 

- The challenge with the point-to-point architecture is that it contains many unique, or quasiunique, interfaces between functional elements, each connected to multiple adjacent elements. This “tangle” of connections creates dependencies between functions and  makes it difficult to change the deployed architecture. If a new function is introduced,  or an existing function expanded or upgraded, **the operators needs to reconfigure multiple adjacent functions and test the new configuration before going live.** This raises the  business cases thresholds to experiment with, and deploy, new services. 

- In effect, **the end user service is tied to the network** , and consequently the operator’s addressable market is artificially limited. This is acceptable where the service set is well  defined and relatively fixed (voice, broadband, etc.), but in the 5G era, where operators  expect to offer a multitude of diverse services that must be able to adapt to fast-changing  demand or industryspecific requirements, a more dynamic and agile architecture is  needed. 

15/49 

- The SBA decouples the end user service from the underlying network and platform infrastructure, and in doing so, enables both functional and service agility. By virtue of  the SBA operating on a cloud-native foundation, it is much simpler for an operator to  add, remove, or modify virtual network functions (VNFs) from a network processing  path (functional agility) and create new service paths on demand (service agility). 

- **3GPP has selected SBA for application in the 5G Core Control Plane (the middle part of Figure 5.4. Service-based interfaces are all based on HTTP and are all denoted with  the legend Nxxx in Figure 5.4.** 

16/49 

#### **5.3.1.  Access and Mobility Management Function** 

The **Access and Mobility Management Function (AMF)** is part of the **control plane processing on the core side** . The AMF receives the **Non-Access Stratum (NAS)** signaling  from the UE via the access network and is also connected to the gNB for control plane  signaling between the access network and the core network. The key functionalities are  as follows: 

- Terminates (Radio) Access Network Control Plane signaling (N2). 

- Terminates NAS Signaling (N1). 

- Provides Access Authentication and Access Authorization. 

- 

   - Provides NAS ciphering and integrity protection. 

- Enables registration management, connection management, reachability management, and mobility management. 

- Provides transport and proxying for **session management (SM)** messages between the UE and the **Session Management Function (SMF)** . 

- Transports SMS messages between the UE and the **Short Message Service Function  (SMSF)** . 

- Supports location services (e.g. routes messages between the UE and the **Location Management Function (LMF)** as well as between the RAN and the LMF). 17/49 

17/49 

## **5.3.2.  Session Management Function (SMF)** 

The SMF takes care of the session management, such as session establishment, modification, and release, including maintenance of the tunnel between the **User Plane Function  (UPF)** and the **access network node** , for example, the gNB. Further functionality includes  the following: 

- Provides UE IP address allocation and management 

- Selects and controls of the UPF 

- Interfaces with policy functions 

- Controls and coordinates charging data collection at the UPF 

- Determines the **Session and Service Continuity (SSC)** mode of a protocol data unit (PDU) session 

18/49 

## **5.3.3.    User Plane Function (UPF)** 

The user plane processing is covered by the UPF. There can be more than one UPF in the  network, **for example, one UPF handling the local traffic with the other UPF handling  all other traffic. Services with very low latency requirements (such as those related to  URLLC, etc.) are well suited for local UPF handling as additional latency due to the  long transmission distance can be avoided** . The key functionalities of the UPF are the  following: 

- Perform all UPFs on the packets: forwarding, routing, marking, quality of service  (QoS), inspection, and so on. 

- Enforce policies received from the **Policy Control Function (PCF)** (via the SMF). 

- Send traffic usage reporting to the SMF for charging. 

- Act as the anchor point for intra-/inter-radio access technology (RAT) mobility. 

- Connect to external networks (N6) or other UPFs. 

19/49 

## **5.3.4. Data Storage Architecture** 

**The Unified Data Repository (UDR) is a common database for all kinds of standardized data structures including Subscription Data, Policy Data, Structured Data for exposure, and Application Data** . Three different network functions can access the UDR to read,  update, delete, and subscribe to notification of data changes. 

**UDM hides application logic from the UDR.** UDM takes care of, for example, generation of authentication credentials, identity handling (both user and subscription),  information storage about serving entities like the AMF and SMF, and SMS delivery  support. 

In addition to standardized structure data, the 5G architecture enables any network function to store unstructured in the **Unstructured Data Storage Function (UDSF)** . **This capability enables a network function to store all UE-related data in the UDSF,** and  thus the network function can become stateless. In **Release 15, this is capability is defined  for the AMF** . 

20/49 

## **5.3.5. Policy Control Function (PCF)** 

**The PCF governs network behavior by applying a unified policy framework** . This is  enabled with the following primary capabilities: 

- Creation of both SM and access management policy association 

- Provision and deletion of policy and charging management decisions 

- Provision and deletion of access and mobility management decisions 

- Delivery of UE access selection and PDU session selection policies to the UE via the  AMF 

- Ability to utilize policy-control-related subscription information and application-specific information stored in the UDR 

- Ability to obtain spending limit reports from the Charging Function Interactions with the NEF c 

- (Network Exposure Function), for example, to obtain  Application-Function-influenced traffi steering authorization 

21/49 

## **5.3.6    Network Exposure Function (NEF)** 

- **Exposes 5G Core capabilities and events to external applications** . Uses the UDR as its data source. 

- Allows third parties to securely provision information to the 5G Core (e.g. Expected UE Behavior). 

- Handles masking of sensitive network information toward external parties. 

22/49 

## **5.3.7    Network Repository Function** 

- **Maintains the network function (NF) profile** of available NF instances and their supported services, and provides NF discovery and selection 

- Selection criteria can include **location (latency), load, Data Network Name (application), access network type, slice, etc** . 

- Provides much **more granular policies and dynamic capabilities** when compared to Domain Name System (DNS) selection 

## **5.3.8    Network Slice Selection** 

- Determines the candidate AMF(s) or AMF Set to be used to serve the UE 

- **Selects which slices the UE can connect** 

- Takes care of mapping slice specific identifiers 

23/49 

### **5.3.9    Non-3GPP Interworking Function** 

**The Non-3GPP InterWorking Function (N3IWF) provides support to connect UEs via  non-3GPP access (only untrusted Wi-Fi access in Release 15** ). This is enabled with the  following primary capabilities: 

- **Support of IPsec tunnel establishment with the UE** in order to authenticate and authorize it to access the 5G core 

- Establishes IPsec Security Association to support PDU Session traffic 

- **Performs tasks related to user plane traffic such as relaying uplink and downlink user  plane packets between UE and UPF and packet marking** 

- Handling of control plane traffic such as relaying NAS signaling between UE and AMF and passing signaling from SMF related to PDU session and QoS 

24/49 

## **5.3.10    Auxiliary 5G Core Functions** 

Table 5.1 presents other network functions as introduced in 3GPP Release 15. 

#### **Name of network function Primary functionality** 

**Table 5.1** Auxiliary 5G core network functions. 

**Short Message Service** Provides necessary interworking functions to enable Short **Function (SMSF)** Message  service between 5G UE and legacy SMS functionality in the network **Authentication Server** Authenticates the UE and provides related keying material for **Function (AUSF)** it 

**Security Edge Protection Proxy (SEPP) Network Data Analytics Function (NWDAF)** 

Provides Message filtering and policing on inter-PLM control plane  interfaces and hides network topology from other vendors as it can  act as a single point of contact Provides slice specific network data analytics to PCF and NSSF 

Obtains location measurements equally from UE and Radio **Location Management** Access  Network 25/49 **Function (LMF)** 

## **5.4    5G RAN Architecture** 

The 5G radio access architecture consists of two basic elements as follows: 

- **Central Unit (CU)** , which is intended to handle relatively higher layers above the physical layer. The physical realization of CU could be either dedicated hardware or a radio-cloud type of implementation. The CU is connected on one hand to the **Distributed Unit (DU)** and on the other hand to the 5G core network ( **Next Generation  Core (NGC)** , as shown in Figure 5.5. 

- The DU, which is located on the cell site together with the antennas and the RF unit. **The DU is expected to handle especially time-critical processing which does not tolerate too much delay to enable processing away from the cell site.** 

In the considerations in 3GPP, the approach with RF only on the site (with antennas)  has not been considered desirable due to the very high transmission requirements  of sending IQ samples. Although such an approach was used in some markets with  LTE, the larger number of antennas as well as the larger bandwidths considered make  the required data rates so massive that they are not often seen in large-scale network  deployments. 

26/49 



<!-- Start of picture text -->
5G Core<br>NG NG<br>CU<br>CU<br>Xn<br>F1 F1 F1 F1<br>DU DU DU DU<br><!-- End of picture text -->

**Figure 5.5** Overall 5G radio **access network architecture** . 

27/49 

## The following interfaces are defined as part of the **5G radio access architecture** : 

- **The F1 interface connects the CU to one or more DUs** . A single CU is expected to be  able to handle multiple DUs. 

- **The Xn-interface connects the different CUs together.** When considering the early deployment architecture with the LTE core (EPC), the interface between LTE eNB  and 5G gNB is called the X2-interface. 

- **The E1 interface facilitates separation of the control and user plane processing of the CU for the CU-CP and CU-UP parts, as shown in Figure 5.2** . The E1 interface is available from the June 2018 specification versions onward. 

- **The NG interface toward the 5G Core (5GC)** . It is divided into the user plane part (NG-U) and the control plane part (NG-C). In the overall reference architecture in  3GPP, NG-U is called the N3 interface, and NG-C is called the N2 interface. 

- The detailed functionalities and protocol stacks for these interfaces are covered in  more detail in later sections of this chapter. 

28/49 

The functional split shown in Figure 5.6 is also called the higher layer functional split.  This is the **only functional split defined in 3GPP in Release 15** . This functional split is  suitable also for the cases when the backhaul has some latency limitations since the  retransmission are controlled locally in the DU. This also allows the CU to be located  relatively farther away than if the retransmissions were controlled on the DU side. 

29/49 

## Packet Data Convergence Protocol (PDCP) 

Radio resource control (RRC) 

Service data adaptation protocol (SDAP) Radio link control (RLC) Medium access control (MAC) 



<!-- Start of picture text -->
5G Core<br>NG NG<br>CU-UP<br>  CU-CP<br>E1 SDAP<br>RRC<br>PDCP-C PDCP-U<br>F1-C F1-U<br>DU Data<br>RLC<br>Control<br>MAC<br>Physical Layer<br><!-- End of picture text -->

**Figure 5.6** 5G radio access network architecture with control and user plane separation for CU with  the higher layer split. 

30/49 

- The aspects of the lower layer functional split have not been covered in 3GPP so far;  the different alternatives were anyway studied during 3GPP Release 15. 

- The approach **was to aim for more functionality in the CU** to facilitate more central handling of functionality and to have less functionality in the RF site together with antennas and RF  units. 

- **Some L1 functionality was anyway seen to be necessary in addition to the RF and antennas in the site to avoid sending I/Q sample** s, as that would have resulted in massive requirements on the backhaul connectivity. This is illustrated in Figure 5.7, which  shows that there is a factor of 40 difference in the data rates estimated when comparing  sending bits after the Packet Data Convergence Protocol (PDCP) layer and when sending I/Q samples for the RF only in the site solution. 

- Considering larger bandwidths than  100 MHz and larger number of antennas would result in an even bigger difference compared to RF only at the site solution. **Moving MAC/RLC to the CU naturally results in  somewhat higher data rates** , as now retransmission handling has moved to the CU, and  thus some packets end up being sent multiple times through the F1 interface in addition  to the extra control signaling that becomes necessary. 

31/49 

A lower layer split with enhanced CPRI (eCPRI) shown in Figure 5.7 is being considered in the O- RAN Alliance [2] organization outside 3GPP, and the interface has also been defined in the Common Public Radio Interface (CPRI) under the name eCPRI, corresponding to the lower layer split options as studied in 3GPP [3]. The key difference with  the eCPRI interface is that in unlike the earlier CPRI interface versions, **eCPRI is packet  based and thus facilitates options other than dark fiber, such as Ethernet** . 3GPP will not  address in Release 15 or 16 further such lower layer functional splits in later releases,  but at least in Release 16 this is not planned to be included. Thus, from that perspective,  the F1 specification in Release 15 covers only the higher layer functional split. The term F2-interface referring to the eCPRI interface has been used outside 3GPP to refer to the interface between the DU (with RF and lower L1) and the CU (upper L1 and other higher  layer functions), but the eCPRI/F2 interface is not covered by the 3GPP specifications.  In CPRI, multiple different options for the lower layer split functional split with eCPRI  were defined, as well as studied also in 3GPP [4]. The options include the following alternatives: 

- Option 7.1, with the split in the downlink direction between the beamforming and  Inverse Fast Fourier Transform (FFT) block, and in the uplink between FFT and  beamforming 

- Option 7.2 with placement between the layer mapping and resource element mapping  in the downlink and FFT and port reduction in the uplink direction 

- Option 7.3 is for the downlink only, between scrambling and modulation functionality 

32/49 

Common Public Radio Interface (CPRI) Packet Data Convergence Protocol (PDCP) Service data adaptation protocol (SDAP) 



<!-- Start of picture text -->
CU CU CU<br>RRC SDAP RRC SDAP RRC SDAP<br>PDCP PDCP<br>PDCP<br>RLC RLC<br>MAC<br>MAC<br>L1 - upper<br>L1<br>CPRI     160 Gbps (dark fiber)<br>F1 4 Gbps eCPRI 10–30 Gbps<br>DU DU DU<br>RLC<br>MAC      L1 - lower<br>L1  RF<br>RF<br>RF<br><!-- End of picture text -->

## **Figure 5.7** Impact on backhaul connectivity with different functional split options. 

33/49 

There is **an impact on the resulting data rates for the fronthaul interface as addressed** in Chapter 9, but clearly the needed transmission capacity is always largely reduced compared to sending pure RF samples to the cell site. Between the different options, there  is the trade-o ff always between how easy the network upgrades are compared to which  operations are easier to be performed closer to the RF than further away. Work done in  the O-RAN Alliance has taken option 7.2 as the basis for the work on the open fronthaul  interface (Figure 5.8). 

## **5.4.1 NG-Interface** 

**The NG interface connects the gNB (5G-RAN) to the 5G Core** . **It is based on the use  of IP transport based on GTP-U and UDP.** Similar to the S1-interface between LTE and the EPC core, the NG interface is also defined to be **an open multivendor interface** .  The NG-interface has been designed in an access-agnostic way, to facilitate convergence  toward and use of the 5G core for other access technologies as well. This would simply  require from the end devices the **ability to use 3GPP-defined NAS signaling** for connection setup/registration. 

34/49 



<!-- Start of picture text -->
Decoding<br>CU<br>Rate Matching<br>RRC SDAP<br>Descrambling<br>PDCP Coding<br>Demodulation<br>RLC<br>Rate Matching IDFT<br>MAC<br>L1 - upper<br>Scrambling Equalizer<br>Split 7.3<br>Modulation Diversity<br>eCPRI 10–30 Gbps Combiner<br>Layer<br>Channel<br>DU Mapping<br>Estimation<br>Split 7.2<br>L1 - lower Resource Element   Resource Element<br>Mapping<br>Demapping<br>RF<br>Beamforming Port Reduction<br>Lower Layer Functional split Split 7.1<br>IFFT FFT<br>CP insertion CP removal<br>Downlink<br>Uplink<br><!-- End of picture text -->

**Figure 5.8** Lower layer functional split alternatives. 

35/49 

The NG-interface protocol stacks for the control and user planes are shown in  Figure 5.9. **The control plane part is based on the use of the Stream Control Transmission Protocol (SCTP) on top of an IP connection** . While **the user plane part transports  the user data** , the key functions of the control plane part of the NG-interface are as  follows: 

- NG interface management 

- UE context and mobility management 

- Transport of NAS messages 

- Paging 

- PDU session management 



<!-- Start of picture text -->
g NB AMF gNB UPF<br>GTP-U GTP-U<br>SCTP SCTP UDP UDP<br>IP   IP<br>IP   IP<br>L2   L2<br>L2   L2<br>L1 L1<br>L1 L1<br>NG-C NG-U<br><!-- End of picture text -->

Stream Control Transmission Protocol (SCTP) GPRS Tunneling Protocol User Plan 

**Figure 5.9** NG-interface control and user plane protocol stacks. 

General Packet Radio Service (GPRS) 2001 

36/49 

## **5.4.2 Xn-Interface** 

**The Xn-interface connects gNBs to another gNB (or to eNB)** . The term Xn-interface is  always used when operating together with the NG-core (5G-core). When the architecture option 3 is used with the 4G EPC core, then the interface is called the X2-interface.  The **Xn-interface protocol stack is shown in Figure 5.10** . As with the X2-interface in  LTE networks, the Xn-interface is defined to enable operation as a multivendor interface. **Figure 5.9 shows the Xn-protocol split** . From the dimensioning point of view, the  Xn-interface differs from the LTE-based X2 interface as the user data is routed via Xn/X2  more continuously than in LTE. In LTE, it was used only for temporary packet forwarding. 

**For the user plane side, the key functionality is data forwarding and flow control, while  on the control plane side of the Xn-interface key functionalities are as follows:** 

- **Xn-interface management** 

- **UE mobility management, including context transfer and RAN paging** 

- **Dual connectivity** 

37/49 



<!-- Start of picture text -->
gNB gNB gNB gNB<br>GTP-U<br>GTP-U<br>XnAP XnAP<br> UDP   UDP<br>SCTP SCTP<br>IP IP<br>IP   IP<br>L2<br>L2<br>L2 L2<br>L1<br>L1 L1<br>  L1<br><!-- End of picture text -->



<!-- Start of picture text -->
Xn User<br>Plane<br><!-- End of picture text -->



<!-- Start of picture text -->
Xn Control<br>Plane<br><!-- End of picture text -->

**Figure 5.10** Xn control and user plane protocols. 



<!-- Start of picture text -->
NG-C NG-U<br>CU-C CU-U<br>SCTP SCTP<br>IP  L2   IP  L2<br>L1 L1<br>E1<br>F1-C F1-U<br>DU<br><!-- End of picture text -->

**Figure 5.11** E1-interface protocol 

38/49 

## **5.4.3. E1-Interface** 

**The E1 interface connects the user plane and control plane parts** of the CU functionality.  The E1 interface was added in the June 2018 version of the specifications, together with  the standalone 5G option and the 5G core. The E1 interface protocol stack is shown in  Figure 5.11. 

## **5.4.4. F1-Interface** 

**The F1-interface connects the CU and DU.** In **Release 15,** the supported functional split,  as presented earlier in this chapter, is the higher layer functional split. The F1-interface  protocol stack is shown in Figure 5.12. 

#### **NG-C** 

#### **NG-U** 



<!-- Start of picture text -->
CU-C CU-U<br>GTP-U<br>DU<br>SCTP UDP<br>GTP-U<br>IP IP<br>SCTP<br>UDP<br>L2 L2<br>IP<br>IP<br>L1 L1<br>L2<br>L2<br>F1-C L1 F1-U<br>L1<br><!-- End of picture text -->

## **Figure 5.12** F1-interface protocol stacks. 

39/49 

## **5.5 Network Slicing** 

- **Network slicing in 5G is intended to address services with different kinds of requirements, while at the same time improving the efficiency of the network** . Some services  require low latencies and need to address local service content, some require high mobility, while other services are close to the current mobile broadband type characteristic without specific requirements on reliability or latency. The slicing principles in 5G allow  a UE to belong to more than a single slice, while still maintaining only a single signaling  connection with the network. 

- The UE is provided information on the available slices when registering for the network (via NAS signaling), and a single UE may be configured for up to eight difference  slices. Once a PDU session is set up, the UE is then signaled the **Network Slice Selection  Assistance Information (NSSAI)** , assuming this has been provided earlier to the UE. On  the basis of this information, the network will select the appropriate slice instance (and  related resources), with the AMF coordinating the actions in the 5G core side. There  is one AMF that is common for all the slices a single UE has. This AMF will obtain  information on which slices are allowed for a given subscription by interfacing with the **Network Slice Selection Function (NSSF)** . The 5G slicing approach allows a single UE to  access both services belonging to a specific slice as well as services which will be handled as the “normal” traffic. Earlier generations were using userspecific priorities, which  would mean the same handling for all services provided for a single UE. 

40/49 

On the 5G-RAN, not too much has been specified in terms of reserving the resources  for the particular slice, but in general **the scheduler is in a key position to ensure that  each slice is provided with suitable handling and resources so that the intended QoS can  be provided** . There is no point, for example, reserving some dedicated piece of spectrum  for a particular slice; rather, the scheduler should always be allowed to select the most  suitable resource taking into account the situation for the whole band (or set of frequency bands) that is available at the gNB. The configuration of radio parameters may  be different for each slice (but does not have to be). If a particular part of spectrum is used for a specific slice, the tolerance for interference would decrease and the frequency  domain scheduling benefits would be degraded. 

**The example in Figure 5.13 shows the different handling for two slices with different  types of service requirements** . The service requiring very low latency is handled with  more local UPF resources compared to the “regular” mobile broadband service. 

With slicing, it is possible to consider **the customers needing different level of service** .  The NSSAI has one or more S-NSSAIs (Single NSSAI). The S-NSSAI identifies each  slice configured for the UE. An example of signaling flow for setting up the slicing  operation is shown in Figure 5.14 with NAS signaling being used to provide slide  information for the UE. 

41/49 



<!-- Start of picture text -->
Local low<br>latency<br>service<br>Configuration of slices (S-<br>User Plane   NSSAI)<br>5G-RAN Function at<br>AMF NSSF<br>UE with local  low<br>Edge<br>Core<br>latency  service and  no  Access Edge Internet Slice selection control<br>mobility<br>by AMF<br>User Plane   5G gNB<br>5G-RAN<br>Function at   Slice 1<br>UE with  MBB  Core site 5G UE<br>service  with  Slice 2<br>mobility<br><!-- End of picture text -->

## **Figure 5.13** Example network slicing use case. 

## **Figure 5.14** Setting up a slice for UE. 

Network Slice Selection  Assistance Information (NSSAI) 

Network Slice Selection Function (NSSF) Access and Mobility Management Function (AMF), 

42/49 

## **5.5.1    Interworking with LTE** 

The focus on the any work related to interworking has been on interworking with LTE.  Release 15 contains the methods that enable interworking between LTE and 5G for both idle and active modes of connection. When losing the coverage of the 5G signal (when  connected to a standalone 5G network), the following alternatives are available: 

- **In idle mode** , the UE can reselect the LTE cell, in which case the UE mobility management (MM) and SM context will be transferred from the 5G core to the EPC. This has  been defined both ways, so when 5G connectivity resumes, the UE can again reselect  5G, and now the context is transferred back from the EPC to the 5G core. Moving  from 5G to 4G is shown in Figure 5.15. 

- **In the active mode** , the handover has been defined in both ways between LTE and 5G,  on the basis of the measurements done by the UE, as discussed in Chapters 6 and 7.  For services like voice, the same IMS can be used, and there is no need to involve  the CS domain in 5G and LTE interworking. An example of active mode handover is  shown in Figure 5.16. 

43/49 



<!-- Start of picture text -->
Tracking  area<br>update<br>EPC<br>=<br>LTE UE context  transfer<br>5G/LTE UE<br>Q<br>5G<br>5G Core<br>=<br><!-- End of picture text -->

## **Figure 5.15** Reselection from 5G to LTE 

44/49 

The active mode mobility is normally based on UE measurements, as discussed in  Chapter 7. Following this, the network side will make a decision on the need for handover. In Figure 5.15, an example of 5G to LTE mobility is shown following the UE  measurement report and gNB decisions that inter-system handover to LTE is needed. 

**3GPP specifications do not support in Release 15 5G interworking with any other  radio technologies other than LTE** . It is being addressed in Release 16 for voice service if there is still a need to add interworking with 3G to cover for possible deployments without existing LTE coverage in the area (and only 3G coverage). A Release 15  UE, when running out of 5G coverage and not finding an LTE network can naturally  select 3G or even 2G, but there is no support for UE context transfer in such a case or  active mode handover possibility directly from 5G to 2G/3G. Once the UE has moved  to the LTE side, the existing interworking mechanisms on the LTE side are naturally available including 2G/3G related interworking if the UE supports 2G and 3G. There is  no radio level interworking with Wi-Fi defined in Release 15. However the untrusted  non-3GPP-related access technologies, such as Wi-Fi, may use the 5G core via the earlier discussed Non-3GPP InterWorking Function (N3IWF) if it is implemented in the  network and the UE is capable of sending the 5G NAS signaling via Wi-Fi. There is no  data aggregation possible with this kind of interworking. So far, 3GPP is not planning to  introduce any of the radio level Wi-Fi interworking solutions (which have been specified  for LTE) in the 5G side in Release 15 or 16 scope. 

45/49 



<!-- Start of picture text -->
UE eNB gNB AMF MME<br>0. PDU session exists<br>1.UE measurement report 2.Handover<br>required<br>3. SM context retrieved<br>4.Relocation<br>request<br>5. SGW selection and<br>bearer establishment<br>(core and eNB)<br>6.Relocation<br>response<br>7.Handover<br>command<br>8.Handover command<br>9.Handover Complete<br>10.Handover Notify<br>11. MME informs SGW and<br>bearers will be<br>Figure 5.16 5G to LTE inter-system handover. modified.<br><!-- End of picture text -->

46/49 

When one considers the practical networks with option 3 and 2 enabled, the architecture looks as depicted in Figure 5.17, In this case, **the gNB is acting both as the secondary  cell for first phase UEs which are not expected to support other architecture alternatives  as well as the primary cell for UEs which support standalone 5G operation** . It is foreseen  that some UE types, especially ones intended for services like URLLC operation, may  end up supporting only standalone 5G operation. Similarly, the LTE eNB will support  both legacy LTE-only UEs as well as UEs which support dual connectivity with 5G. 

**Figure 5.17** Example interworking between architecture options 2 and 3. 



<!-- Start of picture text -->
EPC 5GC<br>User plane<br>  Control plane 5G<br>  Control plane LTE<br>LTE eNodeB 5G BTS<br><!-- End of picture text -->







LTE UE Option 3 UE  Option 2 UE 

47/49 

## **5.6 Summary** 

The 5G radio operated with the 5G core enables many features beyond the capabilities of LTE, including the new flow-based QoS, support for local services, and network  slicing. Further, the new core has been designed to enable support for the URLLC service, which allows the use of 5G to be expanded for industrial applications in addition to  many other use cases. The overall architecture has been designed to enable cloud-native  implementation, not only for the core but also for the radio functionality in the CU side.  5G radio and the 5G core provide different means for interworking with LTE, ranging from the connected mode and idle mode mobility, all the way to dual connectivity.  The architectures becoming operational first, non-standalone 5G operation with EPC  followed by standalone 5G with 5G core, can interwork well and provide a solution for legacy co-existence together with full end-to-end 5G. 

The 5G core also enables connectivity from access networks other than 3GPP-based  networks, as long as the devices support the 3GPP-based connection establishment  signaling (3GPP NAS), as the 5G-core-related procedures have been made access independent. 

48/49 

## **References** 

- [1] 3GPP Tdoc RP-161266 (2016).5G architecture options – full set, Deutsche Telecom.  June 2016. 

- [2] O-RAN Alliance. https://www.o-ran.org 

- [3] Common Public Radio Interface. www.cpri.info 

- [4] 3GPP TR 38.801 (2017). Study on new radio access technology: Radio access architecture and interfaces. March 2017. 

49/49 

