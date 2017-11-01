// Usage:  
// Replace disabled with TinyLink required valid pin modes  
// MODE can be chosen from {gpio, pwm, pruin, pruout, i2c, uart, spi}  
  
#ifndef TL_USERPINCONFIG_H  
#define TL_USERPINCONFIG_H  
  
#ifdef P8_11_MODE  
#undef P8_11_MODE  
#define P8_11_MODE gpio  
#endif  
  
#ifdef P9_11_MODE  
#undef P9_11_MODE  
#define P9_11_MODE uart  
#endif  
  
#ifdef P9_13_MODE  
#undef P9_13_MODE  
#define P9_13_MODE uart  
#endif  
  
#ifdef SDS018_Serial  
#undef SDS018_Serial  
#define SDS018_Serial TL_Serial2  
#endif  
  
#ifdef P9_37_MODE  
#undef P9_37_MODE  
#define P9_37_MODE uart  
#endif  
  
#ifdef P9_38_MODE  
#undef P9_38_MODE  
#define P9_38_MODE uart  
#endif  
  
#ifdef U_BLOX_Serial  
#undef U_BLOX_Serial  
#define U_BLOX_Serial TL_Serial1  
#endif  
 
#endif  