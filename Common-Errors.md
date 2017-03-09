Here are a couple common errors that we've encountered.

### LTC6804 getting PEC errors
Could be because of a variety of issues, but common ones are: bad connector between isoSPI and segment board, wrong `module_cell_count` array values, wrong value for `num_modules`, and no PULLUP resistor set on the SPI lines (internal to the LPC) or external. Also, remember to pull the latest version of lpc11cx4-library.
