This is a comprehensive overview of all the parameters used in the software meant to be a more technical explanation. 

Most users probably change only very few of these and leave the others untouched.


| PARAMETER | DEFAULT VALUE | DESCRIPTION |
| --- | --- | --- |

| T1, T2 | -- | first aquisition window (from T1 to T2) in Hours of day |

| T3,T4 | -- | second aquisition window (from T1 to T2) in Hours of day |

| on | -- | acquisition on time in seconds |

| ad | -- | acquisition file size in seconds |

| ar | -- | acquisition rate, i.e. every ar seconds. If (ad < on) then continuous acquisition |



typedef struct
{	uint16_t on;	// acquisition on time in seconds
	uint16_t ad;	// acquisition file size in seconds
	uint16_t ar;	// acquisition rate, i.e. every ar seconds (if < on then continuous acqisition)
	uint16_t T1,T2; // first aquisition window (from T1 to T2) in Hours of day
	uint16_t T3,T4; // second aquisition window (from T1 to T2) in Hours of day
} ACQ_Parameters_s;

typedef struct
{  int32_t thresh;     // power SNR for snippet detection
   int32_t win0;       // noise estimation window (in units of audio blocks)
   int32_t win1;       // detection watchdog window (in units of audio blocks typicaly 10x win0)
   int32_t extr;       // min extraction window
   int32_t inhib;      // guard window (inhibit follow-on secondary detections)
   int32_t nrep;       // noise only interval (nrep =0  indicates no noise archiving)
} SNIP_Parameters_s;

#define MUST_CLOSE 0 // initial value (can be -1: ignore event trigger or 0: implement event trigger)

#define MQUEU 550 // number of buffers in aquisition queue
#define MDEL 10   // maximal delay in buffer counts (128/fs each; 128/48 = 2.5 ms each)