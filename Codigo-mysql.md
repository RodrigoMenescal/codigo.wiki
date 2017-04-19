IF (SELECT 'batata') THEN ... é sempre falso
 O SELECT, aparentemente, tem que retornar um booleano ou inteiro (0 pra falso, qualquer outra coisa pra verdadeiro)
 O MySQL tenta converter string pra inteiro/booleano YOLO geral
 'abc' e '0abc' são falsos
 '1abc' é verdadeiro
 Tenta    if(select COUNT(*) from clientes_usuarios where email COLLATE utf8_unicode_ci = @email)
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

CREATE DEFINER=`xxxxxxx`@`xxxxxxxxx` PROCEDURE `sp_loginCliente`(in pEmail varchar(90))
BEGIN

	DECLARE EXIT HANDLER FOR SQLEXCEPTION, SQLWARNING
	BEGIN
    select 'Ocorreu um erro!!'
		ROLLBACK;
	END;
    set @email = pEmail;
    START TRANSACTION;
    if(select COUNT(*) from clientes_usuarios where email COLLATE utf8_unicode_ci = @email)
    then
		select * from clientes_usuarios where email COLLATE utf8_unicode_ci = @email;
    else
		select 'teste';
    end if;
END