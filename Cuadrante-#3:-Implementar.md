# DISEÑO MODELO ENTIDAD-RELACION
# INVENTARIO DE SERVICIOS
<table>
<tr>
<td colspan="4" sytle="width":33%>NOMBRE: Inicio de Sesión</td>
</tr>
<tr>
<td colspan="4">OBETIVO: El usuario ingresa usuario y contraseña para poder autenticarse y acceder a las funcionalidades de la aplicación</td>
</tr>
<tr>
<th>Método</th>
<th>URL</th>
<th>Parámetros</th>
<th>Datos</th>
</tr>
<tr>
<td>POST</td>
<td>/login</td>
<td>
 {

    "email" : string,
    "password" : string
}
</td>
<td>
{

    "auth": Boolean,
    "status": string,
    "token": string

}

</td>
</tr>
</table>

<table>
<tr>
<td colspan="4">NOMBRE: Registro </td>
</tr>
<tr>
<td colspan="4">OBJETIVO: El usuario ingresa sus datos para poder acceder a las funcionalidades de la aplicación </td>
</tr>
<tr>
<th>Método</th>
<th>URL</th>
<th>Parámetros</th>
<th>Datos</th>
</tr>
<tr>
<td>POST</td>
<td>/Sing in</td>
<td>
{


    "name": string,
    "last name": string
    “email”: string
    “password”: string
}
</td>
<td>
{

    "auth": Boolean,
    "status": string,
    "token": string
}


</td>

</tr>
</table>

<table>
<tr>
<th colspan="4">NOMBRE: Roles</th>
</tr>
<tr>
<th colspan="4">OBJETIVO: el usuario elige el rol a ocupar en la aplicación</th>
</tr>
<tr>
<th>Método</th>
<th>URL</th>
<th>Parámetros</th>
<th>Datos</th>
</tr>
<tr>
<td></td>
<td></td>
<td></td>
<td></td>
<tr/>
</table>

<table>
<tr>
<th colspan="4">NOMBRE: Roles</th>
</tr>
<tr>
<th colspan="4">OBJETIVO: el usuario elige el rol a ocupar en la aplicación</th>
</tr>
<tr>
<th>Método</th>
<th>URL</th>
<th>Parámetros</th>
<th>Datos</th>
</tr>
<tr>
<td>POST</td>
<td></td>
<td></td>
<td></td>

</tr>

</table>

<table>
<tr>
<th colspan="4">NOMBRE</th>
</tr>
<tr>
<th>Método</th>
<th>URL</th>
<th>Parámetros</th>
<th>Datos</th>
</tr>
</table>

<table>
<tr>
<th colspan="4">NOMBRE</th>
</tr>
<tr>
<th>Método</th>
<th>URL</th>
<th>Parámetros</th>
<th>Datos</th>
</tr>
</table>