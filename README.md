# TrackCom – ISS Secure Component Tracking

Trackcom_v is a modern application React + Vite frontend with a Node/Express backend integrating Hedera HTS/HCS 
on logging and verifying component lifecycle events for the International Space Station, utilizing
 Hedera’s core services.

## Development

```sh
# Clone the project
git clone https://github.com/Gueyeelpapinho/Trackcom_v.git
#install
npm install --legacy-peer-deps
npm run dev         # frontend
npm run dev:server  # backend
npm run dev:all     # both
```
## Different features of the app
 1. Registration : A new component (e.g., a sensor) is tokenized (an NFT is
 created) on Hedera on the ground.
 
 2.  ISS Operation (Simulation) : The astronaut (user) registers the component.
 The application sends an HCS message: "Sensor replacement completed by Astronaut B- 2025/10/05 15:30:00 GMT".

 3. Verification (Ground) : The ground control team views the dashboard and
 instantly sees the update, which is verifiable by consensus. The history cannot be
 altered, ensuring data trust.


 ## Strategic Impact and Future Prospects

 The TRACKCOM project goes beyond inventory management; it establishes a foundation of digital trust for future space operations.

 
 ## RFID Integration – Future Development
To further enhance the physical traceability of ISS components, we plan to integrate RFID (Radio Frequency Identification) technology into TrackCom_v.

### What is RFID?
RFID allows objects to be identified automatically and wirelessly using radio waves. Each component is tagged with a small chip (RFID tag), which can be read by a scanner without direct contact.

### Why combine RFID with Hedera?
By linking each RFID scan to a Hedera Consensus Service (HCS) transaction, we ensure that every physical movement or operation is:

•Securely timestamped

•Cryptographically verifiable

•Immutable and auditable

### RFID vs Hedera – Complementary   Roles

While RFID and Hedera serve different purposes, they complement each other perfectly. RFID provides fast, contactless identification of physical components using small embedded chips. These chips store limited data directly on the object, making them ideal for quick scans and local verification. In contrast, Hedera Consensus Service offers a secure and distributed way to log events, with virtually unlimited storage and cryptographic guarantees. By combining RFID's physical tracking with Hedera's digital audit trail, TrackCom_v ensures that every component is both locally identifiable and globally verifiable—creating a robust system for space-grade logistics.

### Vision
In future versions, TrackCom will:

 •Detect RFID scans in real time

 •Automatically log events to Hedera

 •Provide a unified dashboard for both physical tracking and digital verification

This hybrid architecture will strengthen the reliability of space logistics, from Earth to orbit.
 
 ### Key Benefits for NASA
 • Increased Safety : Reduction of operational risk thanks to an undisputed maintenance
 history.
 
 • Predictive Maintenance : Reliable data allows for optimizing the remaining lifespan of
 parts and planning replacements with high accuracy.
 
 • Interplanetary Logistics : The developed model is directly applicable to future orbital
 structures (Gateway) or lunar bases, which require logistical autonomy.



 # Hedera Certification link
 Sanskriti Verma:  (https://drive.google.com/file/d/14JgnsvU848ZDASNrWDF-tuW9siiryDbA/view?usp=sharing) or download it directly here (https://certs.hashgraphdev.com/2cf155dd-9815-420a-a67b-2140d11cccaa.pdf)
 
 Elhadji Maguette Gueye: (https://drive.google.com/file/d/1S4tGoSk7tNSsjQZ5EEh6gHZrRqSenp4J/view?usp=sharing) or download it directly here (https://certs.hashgraphdev.com/cab34311-662e-4c00-95ec-4746f35c8593.pdf)

## YOUTUBE And WEBAPP
YouTube: https://youtu.be/oMG6gd-Zdpg?si=33mkIgeX6WQEuNq9 
&
WebApp: https://preview--star-chain.lovable.app/
