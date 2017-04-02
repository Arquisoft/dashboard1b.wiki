CREATE TABLE ciudadano(
	idCiudadano bigint PRIMARY KEY NOT NULL,
	nombre VARCHAR(80),
	apellidos VARCHAR(80),
	email VARCHAR(80),
	fechaNacimiento DATE,
	residencia VARCHAR(80),
	nacionalidad VARCHAR(80),
	dni VARCHAR(80),
	password VARCHAR(80),
	privilegios BOOLEAN
	);
	
CREATE TABLE sugerencia(
	id serial PRIMARY KEY NOT NULL,
	idCiudadano serial REFERENCES ciudadano,
	titulo VARCHAR(20),
	fecha DATE,
	aprobacion BOOLEAN,
	votos bigint
);	

CREATE TABLE comentario(
	id serial PRIMARY KEY NOT NULL,
	idSugerencia serial REFERENCES sugerencia,
	idCiudadano serial REFERENCES ciudadano,
	texto varchar(200)
);