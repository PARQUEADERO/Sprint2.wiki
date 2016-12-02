Para php los mensajes en el log se disparan como si fueran mensajes de error y se guardan en el log de error de php.

$message = " [{$file}] puestos ocupados	".PHP_EOL;//mensaje al log
                              error_log($message);