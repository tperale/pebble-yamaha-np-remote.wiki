# Change channel request.

## CD

```
<?xml version="1.0" encoding="utf-8"?><YAMAHA_AV cmd="PUT"><System><Input><Input_Sel>CD</Input_Sel></Input></System></YAMAHA_AV>
```

## Tuner

```
<?xml version="1.0" encoding="utf-8"?><YAMAHA_AV cmd="PUT"><System><Input><Input_Sel>TUNER</Input_Sel></Input></System></YAMAHA_AV>
```

## USB

```
<?xml version="1.0" encoding="utf-8"?><YAMAHA_AV cmd="PUT"><System><Input><Input_Sel>USB</Input_Sel></Input></System></YAMAHA_AV>
```

## Server

```
<?xml version="1.0" encoding="utf-8"?><YAMAHA_AV cmd="PUT"><System><Input><Input_Sel>SERVER</Input_Sel></Input></System></YAMAHA_AV>
```

## NetRadio

```
<?xml version="1.0" encoding="utf-8"?><YAMAHA_AV cmd="PUT"><System><Input><Input_Sel>NET RADIO</Input_Sel></Input></System></YAMAHA_AV>
```

## Spotify

```
<?xml version="1.0" encoding="utf-8"?><YAMAHA_AV cmd="PUT"><System><Input><Input_Sel>Spotify</Input_Sel></Input></System></YAMAHA_AV>
```

## Airplay

```
<?xml version="1.0" encoding="utf-8"?><YAMAHA_AV cmd="PUT"><System><Input><Input_Sel>AirPlay</Input_Sel></Input></System></YAMAHA_AV>
```

## Aux 1

```
<?xml version="1.0" encoding="utf-8"?><YAMAHA_AV cmd="PUT"><System><Input><Input_Sel>AUX1</Input_Sel></Input></System></YAMAHA_AV>
```

## Aux 2

```
<?xml version="1.0" encoding="utf-8"?><YAMAHA_AV cmd="PUT"><System><Input><Input_Sel>AUX2</Input_Sel></Input></System></YAMAHA_AV>
```

## Digital 1

```
<?xml version="1.0" encoding="utf-8"?><YAMAHA_AV cmd="PUT"><System><Input><Input_Sel>DIGITAL1</Input_Sel></Input></System></YAMAHA_AV>
```

## Digital 2

```
<?xml version="1.0" encoding="utf-8"?><YAMAHA_AV cmd="PUT"><System><Input><Input_Sel>DIGITAL2</Input_Sel></Input></System></YAMAHA_AV>
```

# Hardware commands

## Toggle tray

```
<?xml version="1.0" encoding="utf-8"?><YAMAHA_AV cmd="PUT"><System><Misc><Tray>Open/Close</Tray></Misc></System></YAMAHA_AV>
```

# Volume commands

## Get volume level

### POST

```
<?xml version="1.0" encoding="utf-8"?><YAMAHA_AV cmd="GET"><System><Volume><Lvl>GetParam</Lvl></Volume></System></YAMAHA_AV>
```

### GET

```
<YAMAHA_AV rsp="GET" RC="0"><System><Volume><Lvl>13</Lvl></Volume></System></YAMAHA_AV>
```

## Volume control

### Up

```
<?xml version="1.0" encoding="utf-8"?><YAMAHA_AV cmd="PUT"><System><Volume><Lvl>Up</Lvl></Volume></System></YAMAHA_AV>
```

### Down

```
<?xml version="1.0" encoding="utf-8"?><YAMAHA_AV cmd="PUT"><System><Volume><Lvl>Down</Lvl></Volume></System></YAMAHA_AV>
```