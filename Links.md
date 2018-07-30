## Misc

- [HCFR](http://www.avsforum.com/forum/139-display-calibration/1393853-hcfr-open-source-projector-display-calibration-software.html) @ AVSForum

## Third party 4K tests and demo videos

Single-color 4К still images:

- [10 bit Gradient Test Patterns](http://www.avsforum.com/forum/139-display-calibration/2269338-10-bit-gradient-test-patterns.html) (2160p HEVC gradient grayscale, Spears Rotating Quantization Artifact)
- [Netflix Test Patterns](https://www.netflix.com/ee/watch/80018593)

- Videos with 4К@HDR:
  - http://demo-uhd3d.com/
  - [Master List of currently available 4k HDR titles, will be updated often](http://www.avsforum.com/forum/465-high-dynamic-range-hdr-wide-color-gamut-wcg/2202713-master-list-currently-available-4k-hdr-titles-will-updated-often.html)

## Documentation

### Encoding

* [x265](http://x265.readthedocs.io/en/default/index.html) documentation
* [YUV4MPEG2](https://wiki.multimedia.cx/index.php/YUV4MPEG2) y4m file/stream format

### Netflix

* [Fast algorithm for HDR video pre-processing](http://www.streamingmedia.com/Downloads/NetflixP32020.pdf)

## Articles

### SMPTE

* [A Perceptual EOTF for Extended Dynamic Range Imagery](https://www.smpte.org/sites/default/files/2014-05-06-EOTF-Miller-1-2-handout.pdf) (May, 2014)
* [Perceptual Signal Coding for More Efficient Usage of Bit Codes](https://www.smpte.org/sites/default/files/23-1615-TS7-2-IProc02-Miller.pdf)
* [Study Group Report High-Dynamic-Range (HDR) Imaging Ecosystem](https://www.smpte.org/sites/default/files/Study%20Group%20On%20High-Dynamic-Range-HDR-Ecosystem.pdf)
* [HDR Master Class](http://set6.tempsite.ws/eventos/palestras/matthew_goldman_set_expo_2016.pdf) (Matthew Goldman, Ericsson; SET Expo, 2016)
* [HDR Master Class](https://www.smpte.org/sites/default/files/section-files/HDR_Master_Class_SMPTE_Atlanta.pdf) (Matthew Goldman, Ericsson; SMPTE, Atlanta, 2017)
* [SMPTE ST 2094 and Dynamic Metadata](https://www.smpte.org/sites/default/files/2017-01-12-ST-2094-Borg-V2-Handout.pdf)  
SMPTE Standards Webcast Series (January, 2017)
* [Monitoring for High Dynamic Range and Wide Colour](https://www.smpte.org/sites/default/files/users/user27446/SMPTE%20Montreal%202017-03-21%20-%20HDR%20waveform%20monitoring%20-%20Gord%20Langdon%20Tektronix%20.compressed.pdf)  
(Gord Langdon, Tektronix, March 2017)

### High Dynamic Range

* [Non-linear Opto-Electrical Transfer Functions for High Dynamic Range Television](http://downloads.bbc.co.uk/rd/pubs/whp/whp-pdf-files/WHP283.pdf)  
(Tim Borer, WHP 283, BBC, July 2014)
* [What is HDR?](http://www.ste-ca.org/images/STE_Presentation_Apil_2016.pdf) (And why should I care?)  
(Mark Turner, Technicolor, April 2016)
* [HDR Demystified](http://files.spectracal.com/Documents/White%20Papers/HDR_Demystified.pdf) (Spectracal)
* Nvidia
  * [UHD Color for Games](https://developer.nvidia.com/sites/default/files/akamai/gameworks/hdr/UHDColorForGames.pdf)
  * [HDR PROGRAMMING](http://on-demand.gputechconf.com/siggraph/2016/presentation/sig1611-thomas-true-high-dynamic-range-rendering-displays.pdf) (Thomas J. True, July 25, 2016)
* [HDR Explained](https://assets.pro.sony.eu/Web/commons/solutions/pdfs/HDR_Explained.pdf) by Sony
* [Ultra High Definition Video Formats and Standardisation](http://www.mediaandbroadcast.bt.com/wp-content/uploads/D2936-UHDTV-final.pdf)
* [ITP Colour Space and Its Compression Performance for HDR and WCG Video Distribution](http://wwwen.zte.com.cn/endata/magazine/ztecommunications/2016/1/articles/201603/P020160311294995790791.pdf)
* Wikipedia on [HDR video](https://en.wikipedia.org/wiki/High-dynamic-range_video)

### Color and Chromatic Adaptation

* Wikipedia articles
  * [Color space](https://en.wikipedia.org/wiki/Color_space)
    * [CIE 1931 color space](https://en.wikipedia.org/wiki/CIE_1931_color_space) - CIE RGB, CIE XYZ
  * [Standard illuminant](https://en.wikipedia.org/wiki/Standard_illuminant)
  * [White point](https://en.wikipedia.org/wiki/White_point)
  * [Luma](https://en.wikipedia.org/wiki/Luma_(video))
  * [Chrominance](https://en.wikipedia.org/wiki/Chrominance)
  * [Chroma subsampling](https://en.wikipedia.org/wiki/Chroma_subsampling)
* [Charles Poynton](http://poynton.com/index.html) - [Video engineering](http://poynton.com/Poynton-video-eng.html)
  * [YUV and luminance considered harmful](http://poynton.ca/PDFs/YUV_and_luminance_harmful.pdf) (2008-01-24)
  * [Constant Luminance](http://poynton.com/notes/video/Constant_luminance.html)
* Glenn Chan Home Reel Articles
  * [Towards Better Chroma Subsampling](http://www.glennchan.info/articles/technical/chroma/chroma1.htm)
  * [Linear Light Rescaling](http://www.glennchan.info/articles/technical/resampling/linearLight.htm)
* [Spectral Sharpening and the Bradford Transform](http://www2.cmp.uea.ac.uk/Research/compvis/Papers/FinSuss_COL00.pdf) (Graham D. Finlayson, Sabine Süsstrunk)
* [ISF Level II](https://imagingscience.com/wp-content/uploads/2017/06/ISF-Level-II-2017-33.3.pdf)
(Imaging Science Foundation, 2017)

## Standards

### International Telecommunication Union (ITU)

* [Rec. ITU-R BT.601-7 (03/2011)](https://www.itu.int/dms_pubrec/itu-r/rec/bt/R-REC-BT.601-7-201103-I!!PDF-E.pdf)  
Studio encoding parameters of digital television for standard 4:3 and wide-screen 16:9 aspect ratios
* [Rec. ITU-R BT.709-6 (06/2015)](http://www.itu.int/dms_pubrec/itu-r/rec/bt/R-REC-BT.709-6-201506-I!!PDF-E.pdf)  
Parameter values for the HDTV standards for production and international programme exchange
* [Rec. ITU-R BT.1729 (04/2005)](https://www.itu.int/dms_pubrec/itu-r/rec/bt/R-REC-BT.1729-0-200504-I!!PDF-E.pdf)  
Common 16:9 or 4:3 aspect ratio digital television reference test pattern
* [Rec. ITU-R BT.1886 (03/2011)](http://www.itu.int/dms_pubrec/itu-r/rec/bt/R-REC-BT.1886-0-201103-I!!PDF-E.pdf)  
Reference electro-optical transfer function for flat panel displays used in HDTV studio production
* [Rec. ITU-R BT.2020-2 (10/2015)](https://www.itu.int/dms_pubrec/itu-r/rec/bt/R-REC-BT.2020-2-201510-I!!PDF-E.pdf)  
Parameter values for ultra-high definition television systems for production and international programme exchange
* [Rec. ITU-R BT.2035 (07/2013)](https://www.itu.int/dms_pubrec/itu-r/rec/bt/R-REC-BT.2035-0-201307-I!!PDF-E.pdf)  
A reference viewing environment for evaluation of HDTV program material or completed programmes
* [Rec. ITU-R BT.2077-2 (06/2017)](https://www.itu.int/dms_pubrec/itu-r/rec/bt/R-REC-BT.2077-2-201706-I!!PDF-E.pdf)  
Real-time serial digital interfaces for UHDTV signals
* [Rec. ITU-R BT.2087 (10/2015)](http://www.itu.int/dms_pubrec/itu-r/rec/bt/R-REC-BT.2087-0-201510-I!!PDF-E.pdf)  
Colour conversion from Rec. ITU-R BT.709 to Rec. ITU-R BT.2020
* [Rec. ITU-R BT.2100-1 (06/2017)](https://www.itu.int/dms_pubrec/itu-r/rec/bt/R-REC-BT.2100-1-201706-I!!PDF-E.pdf)  
Image parameter values for high dynamic range television for use in production and international programme exchange
* [Rec. ITU-R BT.2111 (12/2017)](https://www.itu.int/dms_pubrec/itu-r/rec/bt/R-REC-BT.2111-0-201712-I!!PDF-E.pdf)  
Specification of colour bar test pattern for high dynamic range television systems
* [Report ITU-R BT.2390-3 (10/2017)](https://www.itu.int/dms_pub/itu-r/opb/rep/R-REP-BT.2390-3-2017-PDF-E.pdf)  
High dynamic range television for production and international programme exchange
* [Report ITU-R BT.2407 (10/2017)](https://www.itu.int/dms_pub/itu-r/opb/rep/R-REP-BT.2407-2017-PDF-E.pdf)  
Colour gamut conversion from Rec. ITU-R BT.2020 to Rec. ITU-R BT.709
* [Report ITU-R BT.2408 (10/2017)](https://www.itu.int/dms_pub/itu-r/opb/rep/R-REP-BT.2408-2017-PDF-E.pdf)  
Operational practices in HDR television production
* [Rec. ITU-T H.264 (04/17)](https://www.itu.int/rec/T-REC-H.264-201704-I/en)  
Advanced video coding for generic audiovisual services
* [Rec. ITU-T H.265 (12/16)](https://www.itu.int/rec/T-REC-H.265-201612-I/en)  
High efficiency video coding
* [Rec. ITU-T H.Sup15 (01/2017)](https://www.itu.int/rec/T-REC-H.Sup15-201701-I/en)  
Conversion and coding practices for HDR/ WCG Y'CbCr 4:2:0 video with PQ transfer characteristics

### Advanced Television Systems Committee (ATSC)

* [A/341 Amendment: 2094-10](https://www.atsc.org/wp-content/uploads/2017/05/S34-262r5-A341-Amendment-2094-10.pdf) (November 30, 2017)
* [ATSC Standard: Video – HEVC With Amendments No. 1 and No. 2](https://www.atsc.org/wp-content/uploads/2017/05/A341-2018-Video-HEVC-1.pdf)  
(Doc. A/341:2018 January 24, 2018)
* [ATSC Candidate Standard: A/341 Amendment – 2094-40](https://www.atsc.org/wp-content/uploads/2018/02/S34-301r2-A341-Amendment-2094-40.pdf)  
(Doc. S34-301r2 February 20, 2018)

### Consumer Technology Association (CTA)

* [CTA-861-G](https://standards.cta.tech/kwspub/published_docs/CTA-861-G_FINAL_revised_2017.pdf)
A DTV Profile for Uncompressed High Speed Digital Interfaces (Rev. November 28, 2017)

### European Telecommunications Standards Institute (ETSI)

* [ETSI GS CCM 001 V1.1.1 (2017-02)](http://www.etsi.org/deliver/etsi_gs/CCM/001_099/001/01.01.01_60/gs_ccm001v010101p.pdf)  
Compound Content Management Specification
* [ETSI TS 101 154 V2.3.1 (2017-02)](https://www.etsi.org/deliver/etsi_ts/101100_101199/101154/02.03.01_60/ts_101154v020301p.pdf)  
Digital Video Broadcasting (DVB); Specification for the use of Video and  
Audio Coding in Broadcasting Applications based on the MPEG-2 Transport Stream 
* [ETSI TS 103 572 V1.1.1 (2018-03)](http://www.etsi.org/deliver/etsi_ts/103500_103599/103572/01.01.01_60/ts_103572v010101p.pdf)  
HDR Signalling and Carriage of Dynamic Metadata for Colour Volume Transform;  
Application #1 for DVB compliant systems
* High-Performance Single Layer High Dynamic Range (HDR) System for use in Consumer Electronics devices
  * [ETSI TS 103 433-1 V1.2.1 (2017-08)](http://www.etsi.org/deliver/etsi_ts/103400_103499/10343301/01.02.01_60/ts_10343301v010201p.pdf)  
  Part 1: Directly Standard Dynamic Range (SDR) Compatible HDR System (SL-HDR1)
  * [ETSI TS 103 433-2 V1.1.1 (2018-01)](http://www.etsi.org/deliver/etsi_ts/103400_103499/10343302/01.01.01_60/ts_10343302v010101p.pdf)  
  Part 2: Enhancements for Perceptual Quantization (PQ) transfer function based High Dynamic Range (HDR) Systems (SL-HDR2)

### DASH Industry Forum (DASH-IF)

* [DASH-IF Interoperability Points](http://dashif.org/wp-content/uploads/2018/04/DASH-IF-IOP-v4.2-clean.pdf) Guidelines for Implementation  
(Version 4.2; April 09, 2018)

### Ultra HD Forum

* [Phase A Guidelines](https://www.ultrahdforum.org/wp-content/uploads/2016/04/Ultra-HD-Forum-Deployment-Guidelines-V1.1-Summer-2016.pdf) (Revision: 1.1; July 15, 2016)
* [Master Class: Preparing for the HDR launch](https://ultrahdforum.org/wp-content/uploads/2016/09/UltraHDForum_MasterClass_FullDeck_Emerald_MondayV2.pdf) (Oct, 2016)
* [Ultra HD Breakfast](https://ultrahdforum.org/wp-content/uploads/UHDF_ConnectedTV_2017_V1-V3.pdf) (London May 2017, Connected TV Summit)
* [White Paper: Dolby Vision and HDR10](http://www.uhd-forum.ch/fileadmin/user_upload/_temp_/Dolby_Vision_and_HDR10.pdf) (September 2016)

### Blu-Ray Disc

* [White Paper: Blu-ray Disc™ Read-Only Format (Ultra HD Blu-ray™)](http://www.blu-raydisc.com/Assets/Downloadablefile/BD-ROM_Part3_V3.1_WhitePaper_160729_clean.pdf)  
Audio Visual Application Format Specifications for BD-ROM Version 3.1 (August 2016)

### Dolby (Vision / Parametric Tone Mapping)

* [Dolby Vision for Content Creators - Documents](https://www.dolby.com/us/en/technologies/dolby-vision/dolby-vision-for-creative-professionals.html#5)
* [An Introduction to Dolby Vision™](https://www.dolby.com/us/en/technologies/dolby-vision/an-introduction-to-dolby-vision.pdf)
* [A Unified Approach to High Dynamic Range for Broadcast and Multiscreen Services](https://www.dolby.com/us/en/technologies/dolby-vision/a-unified-approach-to-high-dynamic-range-for-broadcast-and-multiscreen-services.pdf)
* [ICtCp white paper](https://www.dolby.com/us/en/technologies/dolby-vision/ICtCp-white-paper.pdf)
* [Subsampling in ICtCp vs YCbCr](https://www.dolby.com/us/en/technologies/dolby-vision/ictcp_vs_ycbcr-subsampling.pdf)
* [Dolby Vision Profiles and Levels](https://www.dolby.com/us/en/technologies/dolby-vision/dolby-vision-profiles-levels-v1-2-93-180420.pdf) (V1.2.93; April 20, 2018)
* [Dolby Vision streams within the HTTP Live Streaming format v1.1](https://www.dolby.com/us/en/technologies/dolby-vision/dolby-vision-streams-within-the-http-live-streaming-format-v1.1.pdf) (March 25, 2016)
* [Dolby Vision streams within the ISO base media file format](https://www.dolby.com/us/en/technologies/dolby-vision/dolby-vision-bitstreams-within-the-iso-base-media-file-format.pdf) (March 25, 2016)
* [Dolby® Vision Streams Within the ISO Base Media File Format, Version 2.0](https://www.dolby.com/us/en/technologies/dolby-vision/dolby-vision-bitstreams-within-the-iso-base-media-file-format-v2.0.pdf) (December 12, 2017)
* [Dolby Vision bitstreams within the MPEG‑2 transport stream format v1.1](https://www.dolby.com/us/en/technologies/dolby-vision/dolby-vision-bitstreams-within-the-mpeg-2-transport-stream-format-v1.1.pdf) (March 25, 2016)
* [Dolby® Vision Streams Within the MPEG-2 Transport Stream Format, Version 1.2](https://www.dolby.com/us/en/technologies/dolby-vision/dolby-vision-bitstreams-in-mpeg-2-transport-stream-multiplex-v1.2.pdf)
* [Dolby Vision streams within the MPEG-DASH format v1.1](https://www.dolby.com/us/en/technologies/dolby-vision/dolby-vision-streams-within-the-mpeg-dash-format-v1.1.pdf) (March 25, 2016)

### Philips (Parameter-based Color Volume Reconstruction)

* [Philips HDR technology White paper](http://www.ip.philips.com/data/downloadables/1/9/7/9/philips_hdr_white_paper.pdf)

### Samsung (HDR+ / Scene-based Color Volume Mapping)

* [SEI message for ST 2094-40](https://www.sra.samsung.com/assets/User-data-registered-itu-t-t35-SEI-message-for-ST-2094-40-v1.1.pdf) (Version: 1.0; 2016.10.09)

### Motion Picture Laboratories, Inc.

* [TR-META-CM 2.6](http://www.movielabs.com/md/md/v2.6/Common_Metadata_v2.6.pdf) (2017-12-11)  
Common Metadata ‘md’ namespace
* [TR-META-RS 1.1](http://www.movielabs.com/md/ratings/doc/v1.1/Common_Ratings_v1.1.pdf) (2014-04-09)  
Common Metadata Ratings Schema Definition
* [TR-META-MMM v1.7](http://www.movielabs.com/md/manifest/v1.7/Manifest_v1.7.pdf) (2017-12-11)  
Common Media Manifest Metadata
* [TR-META-MMC v1.0](http://www.movielabs.com/md/mmc/v1.0/Manifest_Core_v1.0.pdf) (2014-01-04)  
Media Manifest Delivery Core
* [TR-META-MEC v2.6](http://www.movielabs.com/md/mec/v2.6/Media_Ent_Core_Metadata_v2.6.pdf) (2017-12-11)  
Media Entertainment Core Metadata ‘mdmec’ namespace
