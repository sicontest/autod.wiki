max_angle = np.max(sensing_info.track_forward_angles)
angle_mean = np.mean(sensing_info.track_forward_angles)
full_std = np.std(sensing_info.track_forward_angles)
back_std = np.std(sensing_info.track_forward_angles[8:10])