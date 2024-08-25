def main():
    value_r, value_g, value_b = hslToRgb(100, 50, 150, 255)
    
    print("RGB = ({},{},{})".format(value_r, value_g, value_b))



def hslToRgb(value_h, value_s, value_l, value_max):
    if value_l < value_max / 2:
        value_min_rgb = int(roundingOff(value_l - value_s * value_l / value_max, 1))
    elif value_l >= value_max / 2:
        value_min_rgb = int(roundingOff(value_l + value_s * value_l / value_max - value_s, 1))
    value_max_rgb = 2 * value_l - value_min_rgb
    
    if 0 <= value_h / 6 and value_h < value_max / 6:
        value_r = value_max_rgb
        # value_g = int(roundingOff((value_h / (value_max / 6)) * (value_max_rgb - value_min_rgb) / value_min_rgb, 1))
        value_g = int(roundingOff(value_h * (value_max_rgb - value_min_rgb) / (value_max / 6) + value_min_rgb, 1))
        value_b = value_min_rgb
        
    elif value_max / 6 <= value_h and value_h < value_max / 6 * 2:
        value_r = int(roundingOff(((((value_max / 6 ) * 2) - value_h) / (value_max / 6)) * (value_max_rgb - value_min_rgb) + value_min_rgb, 1))
        value_g = value_max_rgb
        value_b = value_min_rgb
        
    elif value_max / 6 * 2 <= value_h and value_h < value_max / 6 * 3:
        value_r = value_min_rgb
        value_g = value_max_rgb
        # value_b = int(roundingOff(((value_h - ((value_max / 6 ) * 3)) / (value_max / 6)) * (value_max_rgb - value_min_rgb) + value_min_rgb, 1))
        value_b = int(roundingOff((value_h - (value_max / 6) * 2) / (value_max / 6) * (value_max_rgb - value_min_rgb) + value_min_rgb, 1))

    elif value_max / 6 * 3 <= value_h and value_h < value_max / 6 * 4:
        value_r = value_min_rgb
        value_g = int(roundingOff(((((value_max / 6 ) * 4) - value_h) / (value_max / 6)) * (value_max_rgb - value_min_rgb) + value_min_rgb, 1))
        value_b = value_max_rgb
        
    elif value_max / 6 * 4 <= value_h and value_h < value_max / 6 * 5:
        value_r = int(roundingOff(((value_h - ((value_max / 6 ) * 4)) / (value_max / 6)) * (value_max_rgb - value_min_rgb) + value_min_rgb, 1))
        value_g = value_min_rgb
        value_b = value_max_rgb
        
    elif value_max / 6 * 5 <= value_h and value_h <= value_max:
        value_r = value_max_rgb
        value_g = value_min_rgb
        value_b = int(roundingOff(((value_max - value_h) / (value_max / 6)) * (value_max_rgb - value_min_rgb) + value_min_rgb, 1))
        
    return value_r, value_g, value_b

from decimal import *
def roundingOff(value, digit):
    rounding = Decimal(str(value)) # 必ず文字列で渡す
    rounding_num = rounding.quantize(Decimal(digit), rounding=ROUND_HALF_UP)
    
    return rounding_num
main()