# Introduction :
In the current implementation, the MM stack is supporting only the 868 Mhz Europe Region. This guide will propose to explain how to implement a New region in MM stack. The MM stack  is already written to easily implement a new region inside it. The LoraWanContainer class defined in [MacLayer.h](https://github.com/LoRaWanMiniMouse/Mini-Mouse/blob/dev/MinimouseSrc/MacLayer.h) propose an implementation of the mac layer common to all the Regions in the LoRaWAn protocol. Above of this , A regional object inheriting of the LoraWanContainer class implement all the Regional specific tasks of the Lorawan Protocol. The [Region.cpp](https://github.com/LoRaWanMiniMouse/Mini-Mouse/blob/dev/MinimouseSrc/Regions.cpp) file proposes an implementation of the Europe 868 Region as describe in the LoRaWan Standard.
The following code gives the LoraRegionEu prototype , this guide will explain the different variables/methods of this class: 
```c++
//template class LoraWanContainer<16,SX1276>;
template < class R >
class LoraRegionsEU : public LoraWanContainer<16,R> {   
public: 
    LoraRegionsEU ( sLoRaWanKeys LoRaWanKeys, R * RadioUser, uint32_t FlashAdress ); 
    ~LoraRegionsEU ( void ) {};
/*********************************************************************/
/*            Define Regional parameter                              */
/*********************************************************************/
    static const int      JOIN_ACCEPT_DELAY1 = 5 ; // define in seconds
    static const int      JOIN_ACCEPT_DELAY2 = 6 ; // define in seconds
    static const int      RECEIVE_DELAY1     = 1 ; // define in seconds
    static const int      TX_POWER           = 14 ; // define in db
    static const int      ADR_ACK_LIMIT      = 64 ;
    static const int      ADR_ACK_DELAY      = 32 ;
    static const int      ACK_TIMEOUT        = 2 ;// +/- 1 s (random delay between 1 and 3 seconds)
    static const uint32_t FREQMIN            = 8630000 ;// MHz/100 coded over 24 bits
    static const uint32_t FREQMAX            = 8700000 ;// MHz/100 coded over 24 bits
    static const int      RX2DR_INIT         = 0;
    
    uint8_t DistriDataRate[8];
    eStatusLoRaWan RegionMaxPayloadSize   ( uint8_t sizeIn ) ;
    void RegionSetDataRateDistribution    ( uint8_t adrMode );
    virtual void RegionGiveNextDataRate   ( void );
protected : 
    virtual void RegionGetCFList                  ( void );
    virtual void RegionGiveNextChannel            ( void ); 
    virtual void RegionSetRxConfig                ( eRxWinType type );
    virtual void RegionSetPower                   ( uint8_t PowerCmd );
    virtual void RegionSetMask                    ( void ) ;
    virtual void RegionInitChannelMask            ( void );
    virtual void RegionDecreaseDataRate           ( void );
    virtual eStatusChannel RegionBuildChannelMask ( uint8_t ChMaskCntl, uint16_t ChMask );
    virtual eStatusLoRaWan RegionIsValidRx1DrOffset     ( uint8_t Rx1DataRateOffset );
    virtual eStatusLoRaWan RegionIsValidDataRate        ( uint8_t temp );
    virtual eStatusLoRaWan RegionIsAcceptableDataRate   ( uint8_t DataRate );
    virtual eStatusLoRaWan RegionIsValidMacFrequency    ( uint32_t Frequency);
    virtual eStatusLoRaWan RegionIsValidTxPower         ( uint8_t Power );
    virtual eStatusLoRaWan RegionIsValidChannelIndex    ( uint8_t ChannelIndex);
    virtual uint8_t RegionGetAdrAckLimit                ( void );
    virtual uint8_t RegionGetAdrAckDelay                ( void );
private :
    uint8_t DistriDataRateInit[8];
    void TxDataRateToSfBw                  ( uint8_t dataRate );
    void Rx2DataRateToSfBw                 ( uint8_t dataRate );
    uint16_t   UnwrappedChannelMask ;                          // this variable is used for multiple linkadr cmds is region dependant at contruction use template
};
```
To Implement a new region, contributor have to implement a new object LoraRegionXX with the same prototype as the one given by the `class LoraRegionsEU `

# How to Implement Regional Default Settings
The Regional default settings are implementing as static const variables in the new class LoraRegionXX.

# Implement Virtual Method.
The LoraWanContainer class requires some methods regional dependent. Contributor have to implement the following methods : 
```c++
protected : 
    virtual void RegionGetCFList                  ( void );
    virtual void RegionGiveNextChannel            ( void ); 
    virtual void RegionSetRxConfig                ( eRxWinType type );
    virtual void RegionSetPower                   ( uint8_t PowerCmd );
    virtual void RegionSetMask                    ( void ) ;
    virtual void RegionInitChannelMask            ( void );
    virtual void RegionDecreaseDataRate           ( void );
    virtual eStatusChannel RegionBuildChannelMask ( uint8_t ChMaskCntl, uint16_t ChMask );
    virtual eStatusLoRaWan RegionIsValidRx1DrOffset     ( uint8_t Rx1DataRateOffset );
    virtual eStatusLoRaWan RegionIsValidDataRate        ( uint8_t temp );
    virtual eStatusLoRaWan RegionIsAcceptableDataRate   ( uint8_t DataRate );
    virtual eStatusLoRaWan RegionIsValidMacFrequency    ( uint32_t Frequency);
    virtual eStatusLoRaWan RegionIsValidTxPower         ( uint8_t Power );
    virtual eStatusLoRaWan RegionIsValidChannelIndex    ( uint8_t ChannelIndex);
    virtual uint8_t RegionGetAdrAckLimit                ( void );
    virtual uint8_t RegionGetAdrAckDelay                ( void );
```
For a detailed description of these methods referred to the doxygen generated from the LoraRegionEU 
