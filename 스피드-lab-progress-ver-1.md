        ## lap_progress에 따라 구분
        ## 번호는 나무위키 그랑프리서킷 코너번호
        if self.track_type == 2 : # Austria, 4.318 km, 코너 8개, 레코드 01:41:93
            ## 1
            if 8.37 <= sensing_info.lap_progress <= 8.6 : throttle = 1; brake = 0
            ## 2
            if sensing_info.speed > 110 and 27.0 <= sensing_info.lap_progress <= 30.0 : throttle = -1; brake = 1
            if 30.23 <= sensing_info.lap_progress <= 30.7 : throttle = 1; brake = 0
            ## 3
            if sensing_info.speed > 110 and 45.84 <= sensing_info.lap_progress <= 48.84 : throttle = -1; brake = 1
            if 49.3 <= sensing_info.lap_progress <= 50.0 : throttle = 1; brake = 0
            ## 4
            if sensing_info.speed < 160 and 57.44 <= sensing_info.lap_progress <= 63.26 : brake = 0
            ## 5
            if sensing_info.speed < 160 and 64.88 <= sensing_info.lap_progress <= 70.0 : brake = 0
            ## 7
            if sensing_info.speed > 110 and 83.15 <= sensing_info.lap_progress <= 84.65 : throttle = -1; brake = 1
            if 85.12 <= sensing_info.lap_progress <= 86.51 : throttle = 1; brake = 0
            ## 8
            if 90.7 <= sensing_info.lap_progress <= 94.23 : throttle = 1; brake = 0
        elif self.track_type == 4 : # Bahrain, 5.412 km, 코너 15개, 레코드 02:10:06
            ## 1
            if sensing_info.speed > 80 and 7.14 <= sensing_info.lap_progress <= 8.14 : throttle = -1; brake = 1
            if 8.71 <= sensing_info.lap_progress <= 8.9 : throttle = 1; brake = 0
            ## 3
            if 10.42 <= sensing_info.lap_progress <= 12.69 : throttle = 1; brake = 0
            ## 4
            if sensing_info.speed > 120 and 21.12 <= sensing_info.lap_progress <= 22.92 : throttle = -1; brake = 1
            if 24.05 <= sensing_info.lap_progress <= 24.24 : throttle = 1; brake = 0
            ## 5
            if sensing_info.speed < 160 and 26.52 <= sensing_info.lap_progress <= 28.22 : brake = 0
            ## 6
            if sensing_info.speed < 160 and 28.41 <= sensing_info.lap_progress <= 30.68 : brake = 0
            ## 7
            if sensing_info.speed < 160 and 30.87 <= sensing_info.lap_progress <= 33.14 : brake = 0
            ## 8
            if sensing_info.speed > 100 and 36.24 <= sensing_info.lap_progress <= 36.74 : throttle = -1; brake = 1
            if 37.69 <= sensing_info.lap_progress <= 38.07 : throttle = 1; brake = 0
            ## 9
            if sensing_info.speed < 160 and 41.67 <= sensing_info.lap_progress <= 44.13 : brake = 0
            ## 10
            if sensing_info.speed > 90 and 44.83 <= sensing_info.lap_progress <= 45.83 : throttle = -1; brake = 1
            ## 11
            if sensing_info.speed > 120 and 57.58 <= sensing_info.lap_progress <= 59.28 : throttle = -1; brake = 1
            if 60.23 <= sensing_info.lap_progress <= 63.64 : throttle = 1; brake = 0
            ## 12
            if sensing_info.speed < 160 and 63.83 <= sensing_info.lap_progress <= 68.94 : brake = 0
            ## 13
            if sensing_info.speed < 170 and 69.51 <= sensing_info.lap_progress <= 73.67 : brake = 0
            ## 14
            if sensing_info.speed > 120 and 85.01 <= sensing_info.lap_progress <= 87.31 : throttle = -1; brake = 1
            if 88.07 <= sensing_info.lap_progress <= 88.26 : throttle = 1; brake = 0
            ## 15
            if 88.45 <= sensing_info.lap_progress <= 89.58 : throttle = 1; brake = 0
        elif self.track_type == 6:  # Germany(호켄하임링), 4.574 km, 코너 16개, 레코드 01:53:87
            ## 1
            if sensing_info.speed > 120 and 5.05 <= sensing_info.lap_progress <= 5.71 : throttle = -1; brake = 1
            if 6.15 <= sensing_info.lap_progress <= 6.37 : throttle = 1; brake = 0
            ## 2
            if sensing_info.speed > 120 and 16.26 <= sensing_info.lap_progress <= 18.24 : throttle = -1; brake = 1
            if 8.71 <= sensing_info.lap_progress <= 8.9 : throttle = 1; brake = 0
            ## 4
            if 21.54 <= sensing_info.lap_progress <= 22.2 : throttle = 1; brake = 0
            ## 6
            if sensing_info.speed > 70 and 42.43 <= sensing_info.lap_progress <= 45.93 : throttle = -1; brake = 1
            if 46.59 <= sensing_info.lap_progress <= 47.03 : throttle = 1; brake = 0
            ## 7
            if 55.16 <= sensing_info.lap_progress <= 56.48 : throttle = 1; brake = 0
            ## 8
            if sensing_info.speed > 120 and 60.98 <= sensing_info.lap_progress <= 61.98 : throttle = -1; brake = 1
            if 62.64 <= sensing_info.lap_progress <= 63.96 : throttle = 1; brake = 0
            ## 10
            if sensing_info.speed > 130 and 65.05 <= sensing_info.lap_progress <= 65.71 : throttle = -1; brake = 1
            if 66.37 <= sensing_info.lap_progress <= 67.47 : throttle = 1; brake = 0
            ## 11
            if sensing_info.speed > 140 and 74.07 <= sensing_info.lap_progress <= 75.16 : throttle = -1; brake = 1
            if 75.38 <= sensing_info.lap_progress <= 77.36 : throttle = 1; brake = 0
            ## 12
            if sensing_info.speed > 130 and 81.76 <= sensing_info.lap_progress <= 82.42 : throttle = -1; brake = 1
            if 83.96 <= sensing_info.lap_progress <= 85.05 : throttle = 1; brake = 0
            ## 13
            if 86.59 <= sensing_info.lap_progress <= 87.03 : throttle = 1; brake = 0
            ## 14
            if 89.01 <= sensing_info.lap_progress <= 89.45 : throttle = 1; brake = 0
            ## 15
            if sensing_info.speed > 120 and 89.55 <= sensing_info.lap_progress <= 90.55 : throttle = -1; brake = 1
            if 91.43 <= sensing_info.lap_progress <= 92.09 : throttle = 1; brake = 0
            ## 16
            if sensing_info.speed > 160 and 92.63 <= sensing_info.lap_progress <= 93.63 : throttle = -1; brake = 1
            if 95.16 <= sensing_info.lap_progress <= 95.82 : throttle = 1; brake = 0
        elif self.track_type == 1:  # China, 5.451 km, 코너 16개, 레코드 02:18:66
            ## 2
            if sensing_info.speed > 110 and 10.22 <= sensing_info.lap_progress <= 11.31: throttle = 0; brake = 0.001
            ## 3 - 4
            if sensing_info.speed > 100 and 12.59 <= sensing_info.lap_progress <= 13.14 : throttle = -1; brake = 1
            if 14.78 <= sensing_info.lap_progress <= 16.97 : throttle = 1; brake = 0
            ## 5
            if sensing_info.speed < 190 and 20.07 <= sensing_info.lap_progress <= 22.45: brake = 0
            ## 6
            if sensing_info.speed > 80 and 25.73 <= sensing_info.lap_progress <= 26.09 : throttle = -1; brake = 1
            if 27.19 <= sensing_info.lap_progress <= 28.83 : throttle = 1; brake = 0
            ## 7
            if sensing_info.speed < 140 and 32.12 <= sensing_info.lap_progress <= 37.41: brake = 0
            ## 8
            if sensing_info.speed < 140 and 37.96 <= sensing_info.lap_progress <= 42.34: brake = 0
            ## 9
            if sensing_info.speed > 120 and 42.34 <= sensing_info.lap_progress <= 43.8 : throttle = -1; brake = 1
            if 44.89 <= sensing_info.lap_progress <= 45.07 : throttle = 1; brake = 0
            ## 10
            if sensing_info.speed > 120 and 45.26 <= sensing_info.lap_progress <= 46.17 : throttle = -1; brake = 1
            if 46.72 <= sensing_info.lap_progress <= 47.08 : throttle = 1; brake = 0
            ## 11
            if sensing_info.speed > 90 and 53.65 <= sensing_info.lap_progress <= 54.93 : throttle = -1; brake = 1
            ## 12
            if sensing_info.speed > 120 and 55.66 <= sensing_info.lap_progress <= 56.02 : throttle = -1; brake = 1
            ## 13
            if sensing_info.speed < 140 and 57.3 <= sensing_info.lap_progress <= 63.14: brake = 0
            ## 14 - 15
            if sensing_info.speed > 70 and 82.48 <= sensing_info.lap_progress <= 85.4 : throttle = -1; brake = 1
            if 86.31 <= sensing_info.lap_progress <= 87.59 : throttle = 1; brake = 0
            ## 16
            if sensing_info.speed > 110 and 91.24 <= sensing_info.lap_progress <= 92.34 : throttle = -1; brake = 1
            if 92.88 <= sensing_info.lap_progress <= 93.07 : throttle = 1; brake = 0
        elif self.track_type == 5:  # Malaysia, 5.543 km, 코너 15개, 레코드 02:22:69
            ## 1
            if sensing_info.speed > 140 and 9.91 <= sensing_info.lap_progress <= 11.35 : throttle = -1; brake = 1
            if 12.61 <= sensing_info.lap_progress <= 13.51 : throttle = 1; brake = 0
            ## 2
            if sensing_info.speed > 90 and 13.69 <= sensing_info.lap_progress <= 14.23 : throttle = -1; brake = 1
            if 15.32 <= sensing_info.lap_progress <= 15.68 : throttle = 1; brake = 0
            ## 3
            if sensing_info.speed < 160 and 15.86 <= sensing_info.lap_progress <= 21.8: brake = 0
            ## 4
            if sensing_info.speed > 110 and 27.75 <= sensing_info.lap_progress <= 29.01 : throttle = -1; brake = 1
            # if 29.73 <= sensing_info.lap_progress <= 29.91 : throttle = 1; brake = 0
            ## 5 - 6
            if sensing_info.speed < 160 and 32.07 <= sensing_info.lap_progress <= 41.8: brake = 0
            ## 9
            if sensing_info.speed > 100 and 56.22 <= sensing_info.lap_progress <= 57.48 : throttle = -1; brake = 1
            if 58.38 <= sensing_info.lap_progress <= 58.56 : throttle = 1; brake = 0
            ## 10 - 11
            if sensing_info.speed < 160 and 58.74 <= sensing_info.lap_progress <= 65.23: brake = 0
            ## 12
            if sensing_info.speed < 160 and 68.29 <= sensing_info.lap_progress <= 71.17: brake = 0
            ## 13
            if sensing_info.speed < 160 and 71.35 <= sensing_info.lap_progress <= 73.51: brake = 0
            ## 14
            if sensing_info.speed > 140 and 75.5 <= sensing_info.lap_progress <= 76.4: brake = 0
            if 77.3 <= sensing_info.lap_progress <= 77.66 : throttle = 1; brake = 0
            ## 15
            if sensing_info.speed > 130 and 91.17 <= sensing_info.lap_progress <= 92.97 : throttle = -1; brake = 1
            if 94.59 <= sensing_info.lap_progress <= 95.86 : throttle = 1; brake = 0
        elif self.track_type == 3:  # Spain(F1), 4.655 km, 코너 16개, 레코드 03:10:67
            ## 1
            if sensing_info.speed > 90 and 6.73 <= sensing_info.lap_progress <= 7.85 : throttle = -1; brake = 1
            if sensing_info.speed > 100 and 56.09 <= sensing_info.lap_progress <= 57.85: throttle = -1; brake = 1
            ## 3
            if sensing_info.speed > 140 and 11.06 <= sensing_info.lap_progress <= 11.22: throttle = 0; brake = 0
            if sensing_info.speed > 140 and 61.06 <= sensing_info.lap_progress <= 61.22: throttle = 0; brake = 0
            ## 4
            if sensing_info.speed > 120 and 16.03 <= sensing_info.lap_progress <= 16.35 : throttle = -1; brake = 1
            if 16.99 <= sensing_info.lap_progress <= 17.95 : throttle = 1; brake = 0
            if sensing_info.speed > 120 and 66.03 <= sensing_info.lap_progress <= 66.35 : throttle = -1; brake = 1
            if 66.99 <= sensing_info.lap_progress <= 67.95 : throttle = 1; brake = 0
            ## 5
            if sensing_info.speed > 80 and 19.55 <= sensing_info.lap_progress <= 19.87 : throttle = -1; brake = 1
            if 20.67 <= sensing_info.lap_progress <= 20.99 : throttle = 1; brake = 0
            if sensing_info.speed > 80 and 69.55 <= sensing_info.lap_progress <= 69.87 : throttle = -1; brake = 1
            if 70.67 <= sensing_info.lap_progress <= 70.99 : throttle = 1; brake = 0
            ## 6
            if sensing_info.speed < 180 and 21.15 <= sensing_info.lap_progress <= 23.4: brake = 0
            if sensing_info.speed < 180 and 71.15 <= sensing_info.lap_progress <= 73.4: brake = 0
            ## 7 - 8
            if sensing_info.speed > 120 and 23.56 <= sensing_info.lap_progress <= 24.36 : throttle = -1; brake = 1
            if 25.0 <= sensing_info.lap_progress <= 26.76 : throttle = 1; brake = 0
            if sensing_info.speed > 120 and 73.56 <= sensing_info.lap_progress <= 74.36 : throttle = -1; brake = 1
            if 75.0 <= sensing_info.lap_progress <= 76.76 : throttle = 1; brake = 0
            ## 9
            if sensing_info.speed > 130 and 26.92 <= sensing_info.lap_progress <= 27.24 : throttle = -1; brake = 1
            if 28.04 <= sensing_info.lap_progress <= 28.37 : throttle = 1; brake = 0
            if sensing_info.speed > 130 and 76.92 <= sensing_info.lap_progress <= 77.24 : throttle = -1; brake = 1
            if 78.04 <= sensing_info.lap_progress <= 78.37 : throttle = 1; brake = 0
            ## 10
            if sensing_info.speed > 90 and 32.85 <= sensing_info.lap_progress <= 33.81 : throttle = -1; brake = 1
            if 34.29 <= sensing_info.lap_progress <= 34.46 : throttle = 1; brake = 0
            if sensing_info.speed > 90 and 82.85 <= sensing_info.lap_progress <= 83.81 : throttle = -1; brake = 1
            if 84.29 <= sensing_info.lap_progress <= 84.46 : throttle = 1; brake = 0
            ## 11
            if sensing_info.speed < 140 and 34.62 <= sensing_info.lap_progress <= 37.02: brake = 0
            if sensing_info.speed < 140 and 84.62 <= sensing_info.lap_progress <= 87.02: brake = 0
            ## 12
            if sensing_info.speed > 120 and 37.18 <= sensing_info.lap_progress <= 37.5 : throttle = -1; brake = 1
            if 38.78 <= sensing_info.lap_progress <= 39.42 : throttle = 1; brake = 0
            if sensing_info.speed > 120 and 87.18 <= sensing_info.lap_progress <= 87.5 : throttle = -1; brake = 1
            if 88.78 <= sensing_info.lap_progress <= 89.42 : throttle = 1; brake = 0
            ## 13
            if sensing_info.speed > 110 and 40.87 <= sensing_info.lap_progress <= 41.67 : throttle = -1; brake = 1
            if sensing_info.speed > 110 and 90.87 <= sensing_info.lap_progress <= 91.67: throttle = -1; brake = 1
            ## 14
            if sensing_info.speed > 80 and 43.11 <= sensing_info.lap_progress <= 43.75 : throttle = -1; brake = 1
            if sensing_info.speed > 80 and 93.11 <= sensing_info.lap_progress <= 93.75: throttle = -1; brake = 1
            ## 15
            if sensing_info.speed > 90 and 44.23 <= sensing_info.lap_progress <= 44.71 : throttle = -1; brake = 1
            if sensing_info.speed > 90 and 94.23 <= sensing_info.lap_progress <= 94.71: throttle = -1; brake = 1
            ## 16
            if 47.12 <= sensing_info.lap_progress <= 48.4 : throttle = 1; brake = 0
            if 97.12 <= sensing_info.lap_progress <= 98.4: throttle = 1; brake = 0