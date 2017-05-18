	Importer.SetPropertyInteger(AI_CONFIG_PP_SBP_REMOVE, aiPrimitiveType_POINT | aiPrimitiveType_LINE);
	const aiScene* pScene = Importer.ReadFile(Filename.c_str(), 
		aiProcess_GenNormals | 
		aiProcess_Triangulate | 
		aiProcess_FlipUVs |
		//aiProcess_GenUVCoords | 
		aiProcess_SortByPType 
		);
	/////////////////////////////////////////////////
	///////////////////////////////////////////////
	const char* str = Importer.GetErrorString();//the value of str is bad allocation,why?
