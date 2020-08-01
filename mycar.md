from DrivingInterface.drive_controller import DrivingController
from operator import itemgetter
import math

class DrivingClient(DrivingController):
    def __init__(self):
        # =========================================================== #
        #  Area for member variables =============================== #
        # =========================================================== #
        # Editing area starts from here
        #
        self.is_debug = False

        self.track_type = 99
        self.track_checking = True
        self.track_name = ["Unknown","China","Austria","Spain(F1)","Bahrain","Malaysia","Germany"]
        self.my_first_pos_val = 99
        self.my_first_pos = ["Center","Left2","Left1","Right1","Right2"]

        self.accident_step = 0
        self.recovery_count = 0
        self.accident_count = 0

        self.is_reverse = False
        self.reverse_steering = 0.0
        #
        # Editing area ends
        # ==========================================================#
        super().__init__()

    def control_driving(self, car_controls, sensing_info):

        # =========================================================== #
        # Area for writing code about driving rule ================= #
        # =========================================================== #
        # Editing area starts from here
        #
        if self.is_debug:
            print("=========================================================")
            print("[MyCar] to middle: {}".format(sensing_info.to_middle))

            print("[MyCar] collided: {}".format(sensing_info.collided))
            print("[MyCar] car speed: {} km/h".format(sensing_info.speed))

            print("[MyCar] is moving forward: {}".format(sensing_info.moving_forward))
            print("[MyCar] moving angle: {}".format(sensing_info.moving_angle))
            print("[MyCar] lap_progress: {}".format(sensing_info.lap_progress))

            print("[MyCar] track_forward_angles: {}".format(sensing_info.track_forward_angles))
            print("[MyCar] track_forward_obstacles: {}".format(sensing_info.track_forward_obstacles))
            print("[MyCar] opponent_cars_info: {}".format(sensing_info.opponent_cars_info))
            print("[MyCar] distance_to_way_points: {}".format(sensing_info.distance_to_way_points))
            print("=========================================================")
        #########################################################################

        ################################################################################################################
        ## STEP 1. 초기 주행 정보 파악 (맵 체크, 초기 출발 위치, 도로 폭 등) #################################################
        ################################################################################################################
        ## 도로의 실제 폭의 1/2 로 계산됨
        half_load_width = self.half_road_limit - 1.25

        ## 전방의 곡선을 인식하기 위해 모든 곡선을 합산
        sum_fwd_angles = sum(sensing_info.track_forward_angles)

        ## Map 정보 체크
        if self.track_type == 99:
            if half_load_width == 7.0:
                if sensing_info.lap_progress < 4.0 and sensing_info.lap_progress > 3.7:
                    if sum_fwd_angles < -2:
                        self.track_type = 2  # Austria
                    elif sum_fwd_angles > 5:
                        self.track_type = 6  # Germany
                    else:
                        self.track_type = 1  # China
            elif half_load_width == 8:
                if sensing_info.lap_progress < 2.0 and sensing_info.lap_progress > 1.0:
                    if sum_fwd_angles < -5:
                        self.track_type = 3  # Spain(F1)
                    else:
                        self.track_type = 5  # Malaysia
            elif half_load_width == 6.5:
                self.track_type = 4  # Bahrain
            else:
                self.track_type = 0  # Not Detected

        if self.track_type != 99 and self.track_checking == True:
            print("[MyCar] Track Name: {}({}m)".format(self.track_name[self.track_type],half_load_width*2))
            self.track_checking = False

        ## 배정받은 레인 정보
        ## 2인용 : (Left1,Right1)
        ## 3인용 : (Left1,Center,Right1)
        ## 4인용 : (Left2,Left1,Right1,Right2)
        if self.my_first_pos_val == 99:
            self.my_first_pos_val = 0
            if len(sensing_info.opponent_cars_info) > 0:
                if sensing_info.to_middle > 0:
                    if sensing_info.to_middle > 5:
                        self.my_first_pos_val = 4
                    elif sensing_info.to_middle > 1 and sensing_info.to_middle < 5:
                        self.my_first_pos_val = 3
                elif sensing_info.to_middle < 0:
                    if sensing_info.to_middle < -5:
                        self.my_first_pos_val = 1
                    elif sensing_info.to_middle < -1 and sensing_info.to_middle > -5:
                        self.my_first_pos_val = 2
                print("[MyCar] My Starting Position: {}".
                      format(self.my_first_pos[self.my_first_pos_val]))
            else:
                print("[MyCar] No Opponents.")
        ################################################################################################################

        ################################################################################################################
        ## STEP 2. 주행에 필요한 각도 계산 ################################################################################
        ################################################################################################################
        ## 전방에 이동할 좌표 구하기, x:도로의 좌우, y:도로의 전후
        way_points = []
        y = math.sqrt(math.pow(sensing_info.distance_to_way_points[0],2)-math.pow(sensing_info.to_middle,2))
        way_points.append({'x':0,'y':y})
        for i in range(9):
            x = way_points[i]['x'] + (10 * math.sin(math.radians(sensing_info.track_forward_angles[i])))
            y = way_points[i]['y'] + (10 * math.cos(math.radians(sensing_info.track_forward_angles[i])))
            way_points.append({'x':x,'y':y})

        ## 전방에 있는 몇 번째  Way Point를 이동 목표로 정할 것인가?
        ref_idx = max(1, min(9,int(sensing_info.speed / 25)))
        target_x = way_points[ref_idx]['x']
        target_y = way_points[ref_idx]['y']

        steering = (math.atan((target_x - sensing_info.to_middle) / target_y) -
                    math.radians(sensing_info.moving_angle)) * 0.4
        ################################################################################################################

        ################################################################################################################
        ## STEP 3. 커브에 따라 엑셀, 브레이크 값 결정  #####################################################################
        ################################################################################################################
        ## 기본 throttle, brake
        throttle = 1
        brake = 0

        ## 일단 170Km/h로 속도 제한
        if sensing_info.speed > 170: throttle = 0; brake = 0.4

        ## 거의 직선 주로라고 판단된다면 Full Throttle
        cheking_angle = abs(sum_fwd_angles)
        if cheking_angle <= 100: throttle = 1; brake = 0
        if sensing_info.speed > 140:
            if cheking_angle > 300: throttle -= 0.2; brake = 0.3;
            if cheking_angle > 500: throttle -= 0.2; steering *= 1.2; brake += 0.1
            if cheking_angle > 600: throttle -= 0.3; steering *= 1.2; brake += 0.2
            if cheking_angle > 700: throttle -= 0.3; steering *= 1.3; brake += 0.2
            if cheking_angle > 900: throttle -= 1.0; steering *= 1.3; brake += 0.2

        is_sharp_curve = False
        for fwd_angle in sensing_info.track_forward_angles:
            if fwd_angle >= 80:
                is_sharp_curve = True
                break

        if is_sharp_curve:
            if sensing_info.speed > 160: throttle = -1; brake = 1
        ################################################################################################################

        ################################################################################################################
        ## STEP 4. 장애물 및 상대차를 고려하여 각도 계산 ####################################################################
        ################################################################################################################
        forward_obstacles = []
        not_available_pos = []
        ## 장애물 리스트 처리
        for obstacle in sensing_info.track_forward_obstacles:
            ## 0m ~ (자동차 속도x0.5)m 사이의 장애물만 고려
            if obstacle['dist'] > 0 and obstacle['dist'] < (sensing_info.speed*0.5) and \
               abs(obstacle['to_middle']) <= (half_load_width + 1.0):
                forward_obstacles.append({'dist':obstacle['dist'],'to_middle':obstacle['to_middle'],'speed':0.0})
                ## 장애물이 있어 주행할 수 없는 위치 지정 (0.5m 단위)
                pos = math.floor((obstacle['to_middle'] - 2) * 2) / 2
                for i in range(9):
                    if pos > half_load_width: pos = half_load_width
                    if pos < -half_load_width: pos = -half_load_width
                    not_available_pos.append(pos)
                    pos += 0.5

        ## 상대차량 리스트 처리
        for opponent in sensing_info.opponent_cars_info:
            ## -2m ~ 20m 사이의 차량만 고려
            if sensing_info.lap_progress > 0.5 and opponent['dist'] > -2 and opponent['dist'] < 20 and \
               abs(opponent['to_middle']) <= (half_load_width + 1.0):
                forward_obstacles.append(opponent)
                ## 상대차량이 있어 주행할 수 없는 위치 지정 (0.5m 단위)
                pos = math.floor((opponent['to_middle'] - 2) * 2) / 2
                for i in range(9):
                    if pos > half_load_width: pos = half_load_width
                    if pos < -half_load_width: pos = -half_load_width
                    not_available_pos.append(pos)
                    pos += 0.5


        if len(forward_obstacles) > 0:
            forward_obstacles = sorted(forward_obstacles, key=itemgetter('dist'))
            available_pos = []
            ## 도로를 좌->우 0.5m 단위로 나누어 위치 저장
            pos = -half_load_width
            for i in range(int(half_load_width * 4) + 1):
                available_pos.append(pos)
                pos += 0.5

            ## 중복 위치 제거
            not_available_pos = list(set(not_available_pos))

            ## 도로상에서 주행할 수 없는 위치 제거
            for not_available in not_available_pos: available_pos.remove(not_available)

            diff_pos = []
            for pos in available_pos:
                diff_pos.append(abs(sensing_info.to_middle-pos))
            ## 현재 주행중인 위치에서 가장 가까운 지점을 선택
            min_idx = diff_pos.index(min(diff_pos))

            target_x = available_pos[min_idx]
            target_y = forward_obstacles[0]['dist']

            steering = (math.atan((target_x - sensing_info.to_middle) / target_y) -
                        math.radians(sensing_info.moving_angle)) * 0.8
        ################################################################################################################

        ################################################################################################################
        ## STEP 5. 추가 보정 및 처리 내용 ################################################################################
        ################################################################################################################
        ## 전방에 장애물이 2개 이상 있는 경우 속도가 너무 빠르면 속도를 줄인다
        if len(forward_obstacles) > 2 and sensing_info.speed > 170:
            throttle = 0.3
            brake = 0.3
        ################################################################################################################

        ################################################################################################################
        ## STEP 6. 역주행, 충돌 등 예외 상황 처리 #########################################################################
        ################################################################################################################
        ## 역주행 방지
        if not self.is_reverse and not sensing_info.moving_forward and sensing_info.speed > 0:
            self.is_reverse = True
            if sensing_info.to_middle > 0:
                self.reverse_steering = 1.0
            else:
                self.reverse_steering = -1.0

        if self.is_reverse:
            steering = self.reverse_steering
            throttle = 1; brake = 0

        if self.is_reverse and sensing_info.moving_forward and sensing_info.speed > 0:
            self.is_reverse = False
            self.reverse_steering = 0.0

        ## 충돌 상황 감지 후 회피 (1~6 단계)
        ## 1. 10Km/h 이상의 속도로 달리는 경우 정상 적인 상황으로 간주
        if sensing_info.speed > 10:
            self.accident_step = self.recovery_count = self.accident_count = 0

        ## 2. 레이싱 시작 후 Speed 1km/h 이하가 된 경우 상황 체크
        if sensing_info.lap_progress > 0.5 and self.accident_step == 0 and abs(sensing_info.speed) < 1.0:
            self.accident_count += 1

        ## 3. Speed 1km/h 이하인 상태가 지속된 경우 충돌로 인해 멈준 것으로 간주
        if self.accident_count > 8:
            self.accident_step = 1

        ## 4. 충돌로 멈춘 경우 후진 시작
        if self.accident_step == 1:
            self.recovery_count += 1
            throttle = -1; steering *= -1; brake = 0

        ## 5. 어느 정도 후진이 되었을 때 정지
        if self.recovery_count > 12:
            self.accident_step = 2
            self.recovery_count = self.accident_count = 0

        ## 6. 충돌을 회피 했다고 간주 후 정상 주행 상태로 돌림
        if self.accident_step == 2:
            throttle = 1; steering = 0.0; brake = 1
            if sensing_info.speed > -1:
                self.accident_step = 0
                throttle = 1; brake = 0
        ################################################################################################################

        car_controls.steering = steering
        car_controls.throttle = throttle
        car_controls.brake = brake

        if self.is_debug:
            print("[MyCar] steering:{:0.3}, throttle:{}, brake:{}" \
                  .format(car_controls.steering, car_controls.throttle, car_controls.brake))

        #
        # Editing area ends
        # ==========================================================#
        return car_controls

    # ============================
    # If you have NOT changed the <settings.json> file
    # ===> player_name = ""
    #
    # If you changed the <settings.json> file
    # ===> player_name = "My car name" (specified in the json file)  ex) Car1
    # ============================
    def set_player_name(self):
        player_name = ""
        return player_name


if __name__ == '__main__':
    print("[MyCar] Start Bot!")
    client = DrivingClient()
    return_code = client.run()
    print("[MyCar] End Bot!")

    exit(return_code)
