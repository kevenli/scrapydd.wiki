
@startuml

package agent{
	TaskExecutor --> CommandRunner
}

package server{
	AddVersionHandler --> CommandRunner
	UploadProject --> CommandRunner
}

CommandRunner *-- ProjectWorkspace

ProjectWorkspace ..> runner

class ProjectWorkspace{
	init()
	find_project_requirements()
	install_requirements()
	pip_install()
	spider_list()
	run_spider()
	find_project_settings()
	put_egg()
	kill_process()
}


class runner{
	command
}

ProcessRunner --> runner : start process
DockerRunner --> runner : start docker container

ProcessRunner o-- IOLoop
DockerRunner o-- IOLoop

ProcessRunner --|> CommandRunner 
DockerRunner --|> CommandRunner
CommandRunner o-- SpiderSetting

class CommandRunner{
	constructor(eggf, workdir=None, settings=None)
	-prepare()
	list() : Future
	crawl() : Future
	kill()
	clear()
}

runner --> SpiderSetting

package scrapy{
	execute <-- runner
	Settings <-- runner
}
@enduml