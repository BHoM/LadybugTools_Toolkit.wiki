Create a plot of the condensation potential for a given set of
    timeseries dry bulb temperature and dew point temperature.

    Args:
        dry_bulb_temperature (pd.Series):
            The dry bulb temperature dataset.
        dew_point_temperature (pd.Series):
            The dew point temperature dataset.
        ax (plt.Axes, optional):
            An optional plt.Axes object to populate. Defaults to None,
            which creates a new plt.Axes object.
        dbt_quantile (float, optional):
            The quantile of the dry bulb temperature to use for the
            condensation potential calculation. Defaults to 0.1.
        dpt_quantile (float, optional):
            The quantile of the dew point temperature to use for the
            condensation potential calculation. Defaults to 0.9.
        **kwargs:
            A set of kwargs to pass to plt.plot.

    Returns:
        plt.Axes: The plt.Axes object populated with the plot.

![2aacd16f-27bf-41cf-b29e-1b6b1aae56eb](https://github.com/user-attachments/assets/e048cc57-f63e-4614-8e39-c647b543e4cb)

    from ladybug.epw import EPW, AnalysisPeriod
    from ladybugtools_toolkit.ladybug_extension.datacollection import collection_to_series
    epw_path = r" paste path to epw file here "
    epw = EPW(epw_path)
    temp = collection_to_series(epw.dry_bulb_temperature)
    dewp = collection_to_series(epw.dew_point_temperature)

    from ladybugtools_toolkit.plot._condensation_potential import condensation_potential
    condensation_potential(temp, dewp)