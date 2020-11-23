CREATE TABLE Turista(
	nombres varchar(60) not null,
    apellidos varchar(60) not null,
    codigo_tu int not null,
    PRIMARY KEY (codigo_tu)
);
CREATE TABLE Negocio(
	nombre_negocio varchar(60) not null,
    tipo_negocio varchar(60) not null,
    nom_responsable varchar(60) not null,
    permiso_laborar varchar(60) not null,
    descripcion varchar(60) not null,
    cod_ne int not null,
    propietario varchar(60) not null,
    cod_co int not null,
    PRIMARY KEY(cod_ne)
);
CREATE TABLE Comerciante(
	nombres varchar(60) not null,
    apellidos varchar(60) not null,
    codigo_co int not null,
	email varchar(100) not null,
    constrasena varchar(60) not null,
    primary key (codigo_co),
    tipo_doc varchar(150) not null,
    numero_id varchar(12) not null);
);![](<a href="https://ibb.co/QdCK9hz"><img src="https://i.ibb.co/m8XcJd1/tablas.png" alt="tablas" border="0"></a>)
