```python
def wind_rh_Extrapolate(data_total):
        """ Extrapolate data beyond mask limits

        MERRA2 applies a mask to data lower than the land surface. This is different
        from the other reanalyses and will introduce errors during interpolation without
        This extra extrapolation step.

        We conduct 1D vertical extrapolation for missing values (9.9999999E14).
        """
       
        # restructure u_total,v_total from [time, lev, lat, lon] to [lat, lon, time, lev]
        data_total = data_total[:,:,:,:].transpose((2,3,0,1))

        # find and fill the value gap
        for i in range(0, len(data_total)):  # for each latitude
            for j in range(0,len(data_total[0])):  # for each longitude
                data_time = data_total[i][j][:]    # take a time slice (time, lev)
                for k in range(0,len(data_time)):  # for each time
                    data_lev = data_time[k][:]     # data at each level for particular time
                    id_interp = []
                    for z in range(0, len(data_lev)):  # for each pressure level
                        if data_lev[z] > 99999:        # note the index of missing data
                            id_interp.append(z)

                        if id_interp != []:            # if there are some missing data somewhere
                            z_top = id_interp[-1] + 1  # get the index of the pressure level one (higher/lower?) than the one that was just added
                            data_lev[id_interp] = data_lev[z_top]  # assign all previously found levels to the same value as the top one  (this might happen a few times)
                        else:
                            data_lev[z] = data_lev[z]  # (redundant) otherwise assign that level as itself

                    data_time[k][:] = data_lev  # replace the data_time slice

                # replace the interpolation value to each single pixel
                data_total[i][j][:] = data_time

        # restructure back
        data_total = data_total[:,:,:,:].transpose((2,3,0,1))

        return data_total
```

this tangle of `for` loops does continuous interpolation along the level dimension.  However, it is very inefficient.


this replacement is 7000 times faster (based on 100 repetitions)
```python
import numpy as np
def constant_extrapolation(all_data):
    """ arr:  array with dimensions [time, lev, lat, lon] """
    
    if np.any(all_data[:, -1, :, :] > 99999):
        raise ValueError("Missing data for an entire column. This might mean the terrain mask includes all the data. Increase max elevation")

    n_lev = all_data.shape[1]
    
    for lev in range(n_lev - 2, 0):  # start from the second-highest pressure level
        missing_index = np.where(all_data[:, lev, :, :] > 99999)
        all_data[:, lev, :, :][missing_index] = all_data[:, lev + 1, :, :][missing_index]  # replace from previous
    
    return(all_data)
    
```


A slightly faster solution could do something like this: https://stackoverflow.com/questions/41190852/most-efficient-way-to-forward-fill-nan-values-in-numpy-array

