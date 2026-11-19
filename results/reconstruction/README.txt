per_channel_reconstruction_error.csv : fold x pool x channel errors (masked channels only)
  mae_raw/interp_raw/mean_raw = mean absolute error in input units for MAE, linear interpolation, training mean; *_z = standardised units; der = derivative channels
window_summary.csv : averages over absorption and continuum windows (mean, min, max over folds)
band_depth_recovery_*.csv : true vs reconstructed band depth; slope 1 = preserved, 0 = flattened
